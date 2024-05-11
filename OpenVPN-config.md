1. Создание корневого сертификата

`/certificate `

`add name=ca country="RU" organization="1cbit" common-name="<ext_ip>" key-size=2048 days-valid=3650 key-usage=crl-sign,key-cert-sign `

`sign ca ca-crl-host=<ext_ip>`

2. Создание сертификата сервера

`/certificate `

`add name=ovpn_srv country="RU" organization="1cbit" common-name="<ext_ip>" key-size=2048 days-valid=3650 key-usage=digital-signature,key-encipherment,tls-server `

`sign ovpn-server ca="ca"`

3. создание лупбэка с внутренним ip сервера

`/interface bridge`

`add comment=VPN name=loopback_vpn protocol-mode=none`

`/ip address`

`add address=10.<b>.<c>.1/24 comment=VPN interface=loopback_vpn network=10.<b>.<c>.0`

4. Создание пула адресов для клиентов сервера

`/ip pool`

`add name=vpn-pool ranges=10.<b>.<c>.100-10.6.51.254`

5. Создание профиля сервера

`/ppp profile`

`add local-address=10.<b>.<c>.1 name=profile-ovpn rate-limit=5M/5M remote-address=vpn-pool`

6. Настройка радиус-авторизации пользователей

`/ppp aaa`

`set use-radius=yes`

`/radius`

`add address=<radius-ip> secret="<radius-key>" service=ppp src-address=<mgmt_ip>`

7. Создание самого сервера

`/interface ovpn-server server`

`set auth=sha1 certificate=ovpn_srv cipher=aes128 default-profile=profile-ovpn enabled=yes`

8. Настройка файрвола

`/ip firewall filter`

`add action=accept chain=input comment="accept openvpn" dst-port=1194 protocol=tcp`

