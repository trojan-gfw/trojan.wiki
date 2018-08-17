The Trojan Protocol has yet to be implemented on any mobile platforms. It would be unlikely for an implementation to come out any time soon, due to the complexity involed. (i.e g to implement a session layer protocol on top of a network layer interface). However, there are still various of workarounds which you can use to make Trojan run on Android, iOS or other platforms.

## Android

Trojan can be compiled in [Termux](https://termux.com), an Android terminal emulator. Follow these steps to build and install it:
```bash
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -41,6 +41,7 @@ if(ENABLE_MYSQL)
     target_link_libraries(trojan ${MYSQL_LIBRARIES})
     add_definitions(-DENABLE_MYSQL)
 endif()
+target_link_libraries(trojan atomic)
 if(WIN32)
     target_link_libraries(trojan wsock32 ws2_32 crypt32)
 else()
```

If you encounter linker errors, you may need to patch the `CMakeLists.txt` before `cmake`:
```patch
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -18,6 +18,7 @@ set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake/")
 find_package(MySQL REQUIRED)
 include_directories(${MYSQL_INCLUDE_DIR})
 target_link_libraries(trojan ${MYSQL_LIBRARIES})
+target_link_libraries(trojan atomic)
 if(WIN32)
     target_link_libraries(trojan wsock32 ws2_32 crypt32)
 else()
```

Next, use [Privoxy](https://www.privoxy.org) to [convert SOCKS5 proxy to HTTP proxy](https://www.privoxy.org/user-manual/config.html#SOCKS), and set system proxy settings to privoxy address and port.

Privoxy can be installed via
```bash
apt install privoxy
```

## iOS

iOS has more restrictions than Android. Therefore, the only way to use trojan is to setup a computer on the same LAN to run trojan and then either:

- Convert SOCKS5 proxy to HTTP proxy by the same means introduced above and set the system proxy settings

OR  
- Use apps like [Potatso](https://potatso.com/en/) to redirect network flow to the SOCKS5 proxy.