# Linux Commands

## File System

```bash
find . -name '*.py'       # find files
grep -r 'pattern' .       # search in files
du -sh *                   # disk usage
df -h                      # free space
```

## Process Management

```bash
ps aux                     # list processes
top                        # interactive monitor
kill -9 <pid>              # force kill
nohup cmd &                # run in background
```

## Networking

```bash
curl -s url | jq .         # fetch JSON
ss -tulpn                  # open ports
ping -c 4 host             # ping
```
