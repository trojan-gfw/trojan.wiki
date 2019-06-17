This article is to explain some of the logs you might see in trojan.

## Client Side (Including Forward)

1. `unknown protocol`: Trojan client received some protocol other than `SOCKS5`. Did you accidentally set up an `HTTP` proxy configuration instead?
1. `cannot establish connection to remote server`: Trojan client is unable to establish a TCP connection to the trojan server. Are you sure the server is up and reachable? You can test it by `traceroute`ing your server or entering its address in a browser.
1. `SSL handshake failed`: Depending on the specific error message, your trojan client might not have trusted your trojan server's certificate. Maybe the certificate has expired. If it's not the case, please download the certificate and point `cert` in the config file of trojan client to the certificate.

## Server Side

1. `valid trojan request structure but possibly incorrect password`: Did you mistype the password in the client config file?

If you have any other entries that you want to add to these lists, feel free to edit this page.
