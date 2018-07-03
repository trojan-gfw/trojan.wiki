The Trojan Protocol hasn't yet been implemented in various mobile platforms. It would be unlikely for the implementations to come out soon because of the complexity it involves (trying to implement a session layer protocol on top of a network layer interface). But there are still some ways (or workarounds) you can utilize trojan on systems like Android, iOS, etc.

## Android

Trojan can be compiled in [Termux](https://termux.com), an Android terminal emulator. Follow these steps to build and install it:
```bash
apt install git clang cmake boost-dev openssl-dev
git clone https://github.com/trojan-gfw/trojan
cd trojan/
cmake -DCMAKE_INSTALL_PREFIX=/data/data/com.termux/files .
make
make install
```

If you encounter linker errors, you may need to patch the `CMakeLists.txt` before `cmake .`:
```patch
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -15,6 +15,7 @@
 find_package(OpenSSL 1.0.2 REQUIRED)
 include_directories(${OPENSSL_INCLUDE_DIR})
 target_link_libraries(trojan ${OPENSSL_LIBRARIES})
+target_link_libraries(trojan -latomic)
 if(WIN32)
     target_link_libraries(trojan wsock32 ws2_32 crypt32)
     if(STATIC)
```

Next, use [Privoxy](https://www.privoxy.org) to [convert SOCKS5 proxy to HTTP proxy](https://www.privoxy.org/user-manual/config.html#SOCKS) and set system proxy settings to privoxy address and port.

Privoxy can be installed via
```bash
apt install privoxy
```

## iOS

iOS has more restrictions than Android. Therefore, the only way to use trojan is to get a computer in the same LAN to run trojan and then either:

- Convert SOCKS5 proxy to HTTP proxy by the same means introduced above and set the system proxy settings, or
- Use apps like [Potatso](https://potatso.com/en/) to redirect network flow to the SOCKS5 proxy.