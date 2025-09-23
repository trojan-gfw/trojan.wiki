sudo docker run -it --name trojan \
     --mount type=bind,source=/etc/trojan/config.json,target=/config/config.json
     -p 443:4443
     trojangfw/trojan