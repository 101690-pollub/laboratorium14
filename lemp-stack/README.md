Uruchomienie aplikacji:
docker compose up -d

Wynik:
time="2026-06-01T18:53:51+02:00" level=warning msg="C:\\Users\\Admin\\Desktop\\lemp-stack\\docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion"
[+] up 67/67
 ✔ Image mysql:8.0                 Pulled                                                                          49.2s
 ✔ Image php:8.2-fpm               Pulled                                                                          49.3s
 ✔ Image phpmyadmin/phpmyadmin:5.2 Pulled                                                                          57.0s
 ✔ Image nginx:1.25                Pulled                                                                          33.4s
 ✔ Network lemp-stack_backend      Created                                                                         0.1s
 ✔ Network lemp-stack_frontend     Created                                                                         0.1s
 ✔ Volume lemp-stack_mysql_data    Created                                                                         0.0s
 ✔ Container lemp_mysql            Started                                                                         9.1s
 ✔ Container lemp_php              Started                                                                         1.2s
 ✔ Container lemp_phpmyadmin       Started                                                                         1.8s
 ✔ Container lemp_nginx            Started                                                                         1.9s


Weryfikacja stanu uruchomionych kontenerów:
docker compose ps

Wynik:
time="2026-06-01T18:56:25+02:00" level=warning msg="C:\\Users\\Admin\\Desktop\\lemp-stack\\docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion"
NAME              IMAGE                       COMMAND                  SERVICE      CREATED              STATUS              PORTS
lemp_mysql        mysql:8.0                   "docker-entrypoint.s…"   mysql        About a minute ago   Up About a minute   3306/tcp, 33060/tcp
lemp_nginx        nginx:1.25                  "/docker-entrypoint.…"   nginx        About a minute ago   Up About a minute   0.0.0.0:4001->80/tcp, [::]:4001->80/tcp
lemp_php          php:8.2-fpm                 "docker-php-entrypoi…"   php          About a minute ago   Up About a minute   9000/tcp
lemp_phpmyadmin   phpmyadmin/phpmyadmin:5.2   "/docker-entrypoint.…"   phpmyadmin   About a minute ago   Up About a minute   0.0.0.0:6001->80/tcp, [::]:6001->80/tcp


Inspekcja sieci w celu potwierdzenia segmentacji topologii:
docker network inspect lemp-stack_backend

Wynik:
[
    {
        "Name": "lemp-stack_backend",
        "Id": "ab7cbd7117b7a685c91bc94cb4716116e162fcebddc340ab12afcd0fc594909d",
        "Created": "2026-06-01T14:54:48.458205373Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.19.0.0/16",
                    "Gateway": "172.19.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Options": {
            "com.docker.network.enable_ipv4": "true",
            "com.docker.network.enable_ipv6": "false"
        },
        "Labels": {
            "com.docker.compose.config-hash": "9611613577571a3d5a51d3aeae74b3026e9c4160b0a5e261ef6897df616dbb27",
            "com.docker.compose.network": "backend",
            "com.docker.compose.project": "lemp-stack",
            "com.docker.compose.version": "5.1.0"
        },
        "Containers": {
            "0dfe811db9bc82e26c35233e73118046392d176667e4a7a515985147f5d3a42c": {
                "Name": "lemp_phpmyadmin",
                "EndpointID": "532a015ed3100df7e1ad042ec91ae58154f4e743a2f2ba7268c892f5846a16f9",
                "MacAddress": "4a:ae:e8:00:e8:fc",
                "IPv4Address": "172.19.0.4/16",
                "IPv6Address": ""
            },
            "4e390c744d8b96989c6d3bae079a8287d5451f751e9fe6461004f24c6aa8c8f2": {
                "Name": "lemp_nginx",
                "EndpointID": "5a63255d30b076e07c41565bd04aa4606467feb6831ec8ca53faf3a1619ae7f9",
                "MacAddress": "62:3e:5d:2a:52:df",
                "IPv4Address": "172.19.0.5/16",
                "IPv6Address": ""
            },
            "b0089afeddb953290134a67593692e8fe60938d0e1addd97b2e9618795c4bfdf": {
                "Name": "lemp_php",
                "EndpointID": "ab82b212e5fb4c16fe0c59eefd34a1aaf381a8c1baead6c59aa8ef82c7c26093",
                "MacAddress": "0e:30:a2:63:f4:37",
                "IPv4Address": "172.19.0.3/16",
                "IPv6Address": ""
            },
            "c4e9aed72c25226e3b9f15b889e1a0bd4e28cb73385b7874ead2ed856c42a408": {
                "Name": "lemp_mysql",
                "EndpointID": "473129601aeb3a5ea568ceefe40d2abfec7b71ab1e7fd10993f45f3da70859cc",
                "MacAddress": "8a:a1:f8:99:e8:f9",
                "IPv4Address": "172.19.0.2/16",
                "IPv6Address": ""
            }
        },
        "Status": {
            "IPAM": {
                "Subnets": {
                    "172.19.0.0/16": {
                        "IPsInUse": 7,
                        "DynamicIPsAvailable": 65529
                    }
                }
            }
        }
    }
]
