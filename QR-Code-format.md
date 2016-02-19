QR Code  
Types of Text  

`shadowvpn://QRCode?description=Overall&server=0.0.0.0&port=1123&password=password&usertoken=&ip=10.7.0.2&subnet=255.255.255.0&dns=8.8.8.8,8.8.4.4,208.67.222.222,208.67.220.220&mtu=1432&route=default`


If you use usertoken,set mtu 1432(1492 (Ethernet) - 20 (IPv4, or 40 for IPv6) - 8 (UDP) - 32 (ShadowVPN)  
If you not use usertoken,set mtu 1440(1492 (Ethernet) - 20 (IPv4, or 40 for IPv6) - 8 (UDP) - 24 (ShadowVPN)  
MTU need to be the same as in server configuration !  

If you use default,set DNS to 8.8.8.8,8.8.4.4,208.67.222.222,208.67.220.220 (foreign DNS only)  
If you use chnroutes,set DNS to 119.29.29.29,223.5.5.5,8.8.4.4,208.67.222.222 (China DNS + foreign DNS)  