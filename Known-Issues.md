**Inactive OpenVpn:**
If when running: systemctl status openvpn-client@sepia.service
You receive an output for inactive open VPN. (something that looks like image below)
![image](https://github.com/WangWNico/ceph/assets/144490480/8a462f22-9ca6-4549-af09-8420b17a7f59)
Go into sudo vim /etc/openvpn/sepia.conf.
Copy the entire file's text.
Then do sudo vim sudo vim /etc/openvpn/client/sepia.conf to create a new conf file.
Inside the file paste the original text.
We must make some modifications.
On the last three lines add /etc/openvpn/ before each /sepia/
Your final file should look like this:
![image](https://github.com/WangWNico/ceph/assets/144490480/04549954-1f9c-4bc2-aebf-fcb3c48211cc)

Now restart your VPN with sudo systemctl restart openvpn-client@sepia.
Then retry systemctl status openvpn-client@sepia.service.
Now your VPN should be active.
Note that this is an ongoing issue and this might not work for you.