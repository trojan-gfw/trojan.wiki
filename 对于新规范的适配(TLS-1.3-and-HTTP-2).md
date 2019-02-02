## TLS 1.3

在OpenSSL 1.1.1发布后，Trojan已完全支持 TLS 1.3 


## HTTP 2

Trojan的职责不是，也不能控制选用何种底层协议,你可以在Trojan下使用包括 HTTP 2 在内的任何协议。
但请记得在服务器的ALPN设置中将 h2 置于优先

