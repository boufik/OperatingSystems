# 1. Disk space

```
df -T                                       # Filesystem type
df -h -T                                    # Human-readable + filesystem type
df -BG                                      # Force everything in GB
duf                                         # Colored, aligned, nicest output (requires apt install duf)
ncdu /                                      # Interactive, drill-down by folder
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT        # Block device tree view
```

**Output of `df -h -T`:**
![df -h -T](./Images/df_h_t.png)




# 2. System check

## 2.1 Load averages
Check if there is unusual demand on the system:
```bash
uptime
```

## 2.2 CPU and processes
```bash
top
htop
```

## 2.3 Memory usage
Check if the system is under memory pressure:
```bash
free -h
```

## 2.4 Disk performance
Check if the I/O poses a bottleneck in the disk performance:
```bash
iostat -xz 1
vmstat 1
```

# 2.5 Resources and processes
Check which processes consume a lot of resources:
```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

# 2.6 Status and logs
```bash
systemctl status nginx
journalctl -u nginx
```




# 3. Visualization

## 3.1 Print non-empty and non-comment lines of a file
```
grep -vE '^\s*#|^\s*$' .env
```