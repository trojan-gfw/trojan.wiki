## TLS 1.3

With the release of OpenSSL 1.1.1, trojan now fully supports TLS 1.3.

## HTTP 2

Which underlying protocol to use is not a part and not in control of trojan, you can have any protocol behind it, including HTTP 2. Just remember to prioritize "h2" in the ALPN section of server config.