# Redis High Availability (HA) Setup

A production-ready Redis High Availability architecture using **Master-Slave Replication** with **Sentinel-based automatic failover**, fully containerized with Docker Compose.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Docker Network                              │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Redis Master │  │ Redis Slave  │  │ Redis Slave-2│          │
│  │  Port: 6379  │◄─│  Port: 6380  │  │  Port: 6381  │          │
│  │  (Writable)  │  │  (Read-Only) │  │  (Read-Only) │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                 │                  │                   │
│         │    Replication   │    Replication   │                   │
│         │◄────────────────┘◄─────────────────┘                   │
│         │                                                        │
│  ┌──────┴───────────────────────────────────────────────┐       │
│  │              Sentinel Cluster (Quorum: 2)            │       │
│  │                                                      │       │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐     │       │
│  │  │ Sentinel-1 │  │ Sentinel-2 │  │ Sentinel-3 │     │       │
│  │  │ Port:26379 │  │ Port:26380 │  │ Port:26381 │     │       │
│  │  └────────────┘  └────────────┘  └────────────┘     │       │
│  └──────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

## Components

| Container | Role | Host Port | Purpose |
|---|---|---|---|
| `redis-master` | Master | 6379 | Primary read/write node |
| `redis-slave` | Slave 1 | 6380 | Read replica, failover candidate |
| `redis-slave-2` | Slave 2 | 6381 | Read replica, failover candidate |
| `redis-sentinel-1` | Sentinel | 26379 | Monitors master, triggers failover |
| `redis-sentinel-2` | Sentinel | 26380 | Monitors master, triggers failover |
| `redis-sentinel-3` | Sentinel | 26381 | Monitors master, triggers failover |

## Quick Start

### 1. Clone and Start
```bash
git clone https://github.com/2coolkalamkaar/Redis-HA.git
cd Redis-HA
```

### 2. Create Sentinel Config Files
Each Sentinel needs its own config file in its own directory:

```bash
mkdir -p sentinel1 sentinel2 sentinel3

# Create sentinel.conf for each
for dir in sentinel1 sentinel2 sentinel3; do
cat > $dir/sentinel.conf << 'EOF'
port 26379
dir /tmp
sentinel monitor mymaster 172.19.0.2 6379 2
sentinel down-after-milliseconds mymaster 4000
sentinel parallel-syncs mymaster 1
sentinel failover-timeout mymaster 10000
EOF
done

# Sentinel rewrites its config at runtime, so directories need write access
chmod 777 sentinel1 sentinel2 sentinel3
```

> **Note:** If using hostnames instead of IPs, add `sentinel resolve-hostnames yes` to each config.

### 3. Launch the Cluster
```bash
docker-compose up -d
```

### 4. Verify
```bash
# Check all containers are running
docker ps --format "table {{.Names}}\t{{.Status}}"

# Check who the current master is
redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster

# Check replication status
redis-cli -p 6379 INFO replication
```

## Sentinel Configuration Explained

```conf
port 26379                                    # Sentinel listens on this port
dir /tmp                                      # Working directory
sentinel monitor mymaster 172.19.0.2 6379 2   # Monitor master at IP:PORT, quorum=2
sentinel down-after-milliseconds mymaster 4000 # Mark master as down after 4s of no response
sentinel parallel-syncs mymaster 1             # 1 slave syncs at a time during failover
sentinel failover-timeout mymaster 10000       # Failover timeout of 10 seconds
```

### Key Parameters

| Parameter | Value | Description |
|---|---|---|
| `quorum` | 2 | Minimum Sentinels that must agree the master is down |
| `down-after-milliseconds` | 4000 | Time (ms) before marking master as subjectively down |
| `parallel-syncs` | 1 | Slaves to reconfigure simultaneously during failover |
| `failover-timeout` | 10000 | Maximum time (ms) for the entire failover process |

## How Automatic Failover Works

When the master goes down, the following happens automatically:

```
1. +sdown    (4.0s)  → One Sentinel marks master as Subjectively Down
2. +odown    (4.1s)  → Quorum agrees → Objectively Down
3. +election (4.2s)  → Sentinels vote for a failover leader
4. +selected (4.3s)  → Leader picks the healthiest slave
5. +promoted (4.5s)  → Slave receives REPLICAOF NO ONE → becomes new Master
6. +switch   (5.0s)  → Other slaves reconfigured to follow the new Master
```

**Measured failover time: ~5-8 seconds** (with `down-after-milliseconds 4000`)

## Failover Simulation Script

Use this script to test your cluster's failover performance:

```bash
#!/bin/bash
# failover_test.sh — Simulate a master crash and measure downtime

# 1. Identify current master
IP=$(redis-cli -p 26379 sentinel get-master-addr-by-name mymaster | head -n 1)
echo "Current Master IP: $IP"

# 2. Record start time and CRASH the master
echo "CRASHING MASTER NOW..."
START_TIME=$(date +%s%3N)
docker stop $(docker ps -q --filter "network=redis-setup_default" | xargs -I{} docker inspect -f '{{if eq (index .NetworkSettings.Networks "redis-setup_default" ).IPAddress "'"$IP"'"}}{{.Name}}{{end}}' {} | sed 's/\///' | head -n 1)

# 3. Poll Sentinel every 100ms until the master IP changes
echo "Monitoring Sentinel for failover..."
while true; do
    NEW_IP=$(redis-cli -p 26379 sentinel get-master-addr-by-name mymaster | head -n 1)
    if [ "$NEW_IP" != "$IP" ]; then
        END_TIME=$(date +%s%3N)
        DOWNTIME=$((END_TIME - START_TIME))
        echo "--------------------------------"
        echo "FAILOVER SUCCESSFUL!"
        echo "Old Master: $IP"
        echo "New Master: $NEW_IP"
        echo "Total Downtime: ${DOWNTIME}ms"
        echo "--------------------------------"
        break
    fi
    sleep 0.1
done
```

## Downtime Tuning Guide

| `down-after-milliseconds` | Expected Downtime | Risk Level | Use Case |
|---|---|---|---|
| `1000` (1s) | ~2-3 seconds | ⚠️ High false positives | Ultra-low latency apps |
| `4000` (4s) | ~5-8 seconds | ✅ Balanced | **Recommended for most apps** |
| `5000` (5s) | ~7-10 seconds | ✅ Stable | General production |
| `30000` (30s) | ~35+ seconds | 🔒 Very conservative | Legacy systems |

> **Warning:** Setting `down-after-milliseconds` below 2000ms can cause "flapping" — where minor network jitters trigger unnecessary failovers, causing more downtime than they prevent.

## Data Persistence

Each Redis node has its own dedicated storage volume to prevent data corruption:

```
./master-data/   → redis-master data (AOF + RDB)
./slave-data/    → redis-slave data
./slave-2-data/  → redis-slave-2 data
```

**Important:** Never share a data volume between two Redis containers. Both containers will try to lock and write to the same files, causing corruption and crashes.

## Errors Encountered & Solutions

### 1. Port Already Allocated
```
ERROR: Cannot start service redis-master: Bind for 0.0.0.0:6379 failed: port is already allocated
```
**Cause:** Old containers from a previous `docker run` command were still holding the ports.
**Fix:** Stop and remove the old containers first:
```bash
docker stop redis_master redis_slave && docker rm redis_master redis_slave
```

### 2. Sentinel Cannot Resolve Hostname
```
FATAL CONFIG FILE ERROR: Can't resolve instance hostname.
```
**Cause:** Redis 7+ does not resolve Docker hostnames by default.
**Fix:** Add `sentinel resolve-hostnames yes` to `sentinel.conf`, or use IP addresses directly.

### 3. Sentinel "Resource Busy" — Cannot Save Config
```
WARNING: Sentinel was not able to save the new configuration on disk!!!: Resource busy
```
**Cause:** Docker bind-mounting a single file (`sentinel.conf`) locks its inode. Sentinel uses atomic rename to save configs, which Docker blocks.
**Fix:** Mount the **directory** instead of the file:
```yaml
# ❌ Wrong — causes "Resource busy"
volumes:
  - ./sentinel1/sentinel.conf:/etc/redis/sentinel.conf

# ✅ Correct — mount the directory
volumes:
  - ./sentinel1:/etc/redis
```

### 4. Sentinel Tilt Mode — Failover Delayed
```
+tilt #tilt mode entered
```
**Cause:** When a Docker container is stopped, its hostname is removed from Docker DNS. Sentinel's DNS lookup fails repeatedly, causing timing anomalies that trigger Tilt Mode (a 30-second safety pause).
**Fix:** Use IP addresses instead of hostnames in `sentinel.conf`:
```conf
# ❌ Causes Tilt Mode when container stops
sentinel monitor mymaster redis-master 6379 2

# ✅ No DNS issues
sentinel monitor mymaster 172.19.0.2 6379 2
```

## Useful Commands

```bash
# Check who is the current master
redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster

# List all slaves
redis-cli -p 26379 SENTINEL slaves mymaster

# Check replication info on any node
redis-cli -p 6379 INFO replication

# Force a manual failover
redis-cli -p 26379 SENTINEL failover mymaster

# Make a node a slave of another
redis-cli -p 6379 REPLICAOF <master-ip> 6379

# Promote a slave to master
redis-cli -p 6380 REPLICAOF NO ONE

# View Sentinel logs
docker logs redis-sentinel-1
```

## License

MIT
