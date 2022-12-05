0. Set symlink to the NetworkManager configuration file

- remove old symlink
```
rm /etc/resolv.conf
```
- create symlink to the NetworkManager configuration file
```
sudo ln -s /var/run/NetworkManager/resolv.conf /etc/resolv.conf
```
1. Create entry for all subdomains of `my-domain.com` for IP `127.0.0.1` in file `my-domain.com.conf`
```
echo 'address=/.my-domain.com/127.0.0.1' | sudo tee /etc/NetworkManager/dnsmasq.d/my-domain.com.conf
```
2. Restart NetworkManager
```
sudo systemctl reload NetworkManager
```