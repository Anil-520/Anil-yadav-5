# Anil-yadav-5
Capture and Analyze Network Traffic Using Wireshark.

UFW

# 1. Check firewall status
sudo ufw status verbose

# 2. Block inbound traffic on port 23 (Telnet)
sudo ufw deny 23/tcp

# 3. Allow SSH on port 22
sudo ufw allow 22/tcp

# 4. Test connection to port 23
nc -zv localhost 23

# 5. Remove block rule for port 23
sudo ufw delete deny 23/tcp

 IPTABLES
 
# 1. List current rules
sudo iptables -L -n -v

# 2. Block inbound TCP traffic on port 23
sudo iptables -A INPUT -p tcp --dport 23 -j DROP

# 3. Allow SSH on port 22
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# 4. Remove rule blocking port 23
sudo iptables -D INPUT -p tcp --dport 23 -j DROP

FIREWALL COMMANDS

# 1. List all firewall rules
Get-NetFirewallRule

# 2. Block inbound traffic on port 23
New-NetFirewallRule -DisplayName "Block_Telnet" -Direction Inbound -LocalPort 23 -Protocol TCP -Action Block

# 3. Allow SSH on port 22
New-NetFirewallRule -DisplayName "Allow_SSH" -Direction Inbound -LocalPort 22 -Protocol TCP -Action Allow

# 4. Remove block rule
Remove-NetFirewallRule -DisplayName "Block_Telnet"

cmd
:: 1. List firewall rules
netsh advfirewall firewall show rule name=all

:: 2. Block port 23
netsh advfirewall firewall add rule name="Block_Telnet" dir=in action=block protocol=TCP localport=23

:: 3. Allow SSH (port 22)
netsh advfirewall firewall add rule name="Allow_SSH" dir=in action=allow protocol=TCP localport=22

:: 4. Remove block rule
netsh advfirewall firewall delete rule name="Block_Telnet"

LINUX IPTABLE 

sudo iptables -L -n -v
sudo iptables -A INPUT -p tcp --dport 23 -j DROP
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -D INPUT -p tcp --dport 23 -j DROP
