# Task 4: Setup and Use a Firewall on Windows/Linux

## Objective
Configure and test basic firewall rules to allow or block traffic using UFW (Uncomplicated Firewall) on Linux.

## Tools Used
- UFW (Uncomplicated Firewall) on Linux
- telnet / netcat (for testing)

## Steps Performed

### 1. Checked UFW installation and status
```bash
sudo apt update
sudo apt install ufw -y
sudo ufw status verbose
```

### 2. Listed current firewall rules
```bash
sudo ufw status numbered
```

### 3. Allowed SSH before enabling UFW (to avoid lockout)
```bash
sudo ufw allow 22/tcp
```

### 4. Enabled UFW
```bash
sudo ufw enable
```

### 5. Added a rule to block inbound traffic on port 23 (Telnet)
```bash
sudo ufw deny 23/tcp
sudo ufw status numbered
```

### 6. Tested the rule
```bash
sudo apt install telnet -y
telnet localhost 23      # blocked - connection refused
telnet localhost 22      # allowed - connection successful
```
Alternative test using netcat:
```bash
nc -zv localhost 23
nc -zv localhost 22
```

### 7. Removed the test block rule (restored original state)
```bash
sudo ufw delete deny 23/tcp
sudo ufw status numbered
```

### 8. Verified final firewall state
```bash
sudo ufw status verbose
```

## Summary: How the Firewall Filters Traffic
UFW acts as a front-end for iptables/netfilter in the Linux kernel. It inspects incoming and outgoing packets and compares them against a defined rule set based on port, protocol, and source/destination address. Packets that match an "allow" rule are permitted through, while packets matching a "deny" rule are dropped or rejected. Rules are processed in order, and any traffic not explicitly allowed follows the default policy (typically deny incoming, allow outgoing). This allows control over which services are reachable from the network, reducing the system's attack surface — for example, blocking insecure protocols like Telnet while permitting secure ones like SSH.

## Deliverables
- Screenshots of:
  - `before_rules.png` — firewall status before changes
  - `after_block_rule.png` — rule added to block port 23
  - `test_blocked_port.png` — failed connection attempt on port 23
  - `test_allowed_port.png` — successful connection attempt on port 22
  - `after_rule_removed.png` — firewall status after restoring original state

## Outcome
Gained hands-on experience with basic firewall management and a practical understanding of how network traffic filtering works using UFW on Linux.
