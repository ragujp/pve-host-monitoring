# 準備
```
apt update
apt install -y smartmontools lm-sensors ipmitool
```
温度
```
sensors-detect
sensors
```
smart
```
smartctl -a /dev/sda
smartctl -a /dev/nvme0
```
ipmi
```
modprobe ipmi_si ipmi_devintf ipmi_msghandler
ipmitool mc info
ipmitool sensor
```

proxmox API token
```
Datacenter
  → Permissions
  → API Tokens
  → Add
PVEAuditor / 
```

```
mkdir -p /opt/proxmox-exporters
cd /opt/proxmox-exporters
```
```
cat > /opt/proxmox-exporters/pve.yml <<'EOF'
default:
  user: prometheus@pve
  token_name: pve-exporter
  token_value: "ここにProxmox API Tokenの値を入れる"
  verify_ssl: false
EOF
```
IPMIありの場合
```
cat > /opt/proxmox-exporters/ipmi.yml <<'EOF'
modules:
  default:
    collectors:
      - ipmi
      - dcmi
EOF
```
動作確認
```
curl -s http://127.0.0.1:9100/metrics | head
curl -s http://127.0.0.1:9221/pve?target=127.0.0.1 | head
curl -s http://127.0.0.1:9633/metrics | head
curl -s http://127.0.0.1:9290/metrics | head
```
