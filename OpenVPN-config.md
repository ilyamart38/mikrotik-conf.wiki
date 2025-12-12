1. Создание корневого сертификата
```
/certificate
add name=ca country="RU" organization="Company-name" common-name="<ext_ip>" key-size=2048 days-valid=3650 key-usage=crl-sign,key-cert-sign
sign ca ca-crl-host=<ext_ip>
```
2. Создание сертификата сервера
```
/certificate
add name=ovpn_srv country="RU" organization="Company-name" common-name="<ext_ip>" key-size=2048 days-valid=3650 key-usage=digital-signature,key-encipherment,tls-server
sign ovpn_srv ca="ca"
```
3. создание лупбэка с внутренним ip сервера (Опционально)
```
/interface bridge
add comment=VPN name=loopback_vpn protocol-mode=none
/ip address
add address=10.<b>.<c>.1/24 comment=VPN interface=loopback_vpn network=10.<b>.<c>.0
```

4. Создание пула адресов для клиентов сервера
```
/ip pool
add name=vpn-pool ranges=10.<b>.<c>.100-10.<b>.<c>.254
```
5. Создание профиля сервера
```
/ppp profile
add local-address=10.<b>.<c>.1 name=profile-ovpn rate-limit=5M/5M remote-address=vpn-pool
```

6. Настройка авторизации пользователей

   6.1 Локальная авторизации пользователей
   ```
   /ppp secret
   add name=<username> password=<password> profile=profile-ovpn service=ovpn
   ```
   6.2 Радиус-авторизации пользователей
   ```
   /radius
   add address=<radius-ip> secret="<radius-key>" service=ppp src-address=<mgmt_ip>
   
   /ppp aaa
   set use-radius=yes
   ```

7. Создание самого сервера
```
/interface ovpn-server server
set auth=sha1 certificate=ovpn_srv cipher=aes128 default-profile=profile-ovpn enabled=yes
```
Для RouterOS v7 синтаксис настройки ovpn-сервера другой!!!

Стоит заметить что в RouterOS v7 появилась возможность пушить необходимые маршруты с сервера.
```
/interface ovpn-server server
add auth=sha1 certificate=ovpn_srv cipher=aes128-cbc default-profile=profile-ovpn disabled=no name=ovpn-server \
    push-routes=192.168.0.0/16,10.0.0.0/8
```
8. Настройка файрвола
```
/ip firewall filter
add action=accept chain=input comment="accept openvpn" dst-port=1194 protocol=tcp
```
9. Создается файл конфигурации для OpenVPN-клиентов с примерно таким содержимым:
```
client
dev tun
windows-driver wintun
proto tcp-client
remote <mikrotik_ext_ip>
port 1194
nobind
persist-key
persist-tun
tls-client
<ca>
-----BEGIN CERTIFICATE-----
MIIDSTCCAjGgAwIBAgIIXL5FuAkObv8wDQYJKoZIhvcNAQELBQAwKzELMAkGA1UE
BhMCUlUxDzANBgNVBAoMBlNhcmRpczELMAkGA1UEAwwCY2EwHhcNMjQwMzExMDIz
MTAyWhcNMzQwMzA5MDIzMTAyWjArMQswCQYDVQQGEwJSVTEPMA0GA1UECgwGU2Fy
ZGlzMQswCQYDVQQDDAJjYTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEB
AKmd+RzMb6sZM76y5kAkQbUHwEpQTVniDb/rbMpirXIMOKOupxk6WNpaF1Vrbpyx
9mbhILD5rZFse+FcgdA1Ctl75F6ex/1i7D6gfBed13g4z0WBU+XNxSnUzOVaHWLj
45Ey/5JnuZO1+ry+zFEWHX5j4A7fHUotASPa9XCu45D1MB7Wwv8vO98VRyad+qme
hZW5v+duxLTAi+8E4A/mc4en0tYgehZNyu/tfKzp81Sorkt3DWpQKbX2uGfgbfB2
kquDTy+ClLezalzrDifHGE0CAwEAAaNxMG8wDwYDVR0TAQH/BAUwAwEB/zAOBgNV
HQ8BAf8EBAMCAQYwHQYDVR0OBBYEFOInTypMO0S2Zzj3dzh7CU2X0fLxMC0GA1Ud
HwQmMCQwIqAgoB6GHGh0dHA6Ly8xMC45Ljk5LjI1NC9jcmwvMS5jcmwwDQYJKoZI
hvcNAQELBQADggEBAB5TCax+L+YFCAjg0OBkPbGYo6gmT1gJhJYNpySaUs0hxEE4
ilhTapDxl3o2NFhsjyGGkQEapp8oQxFnRptChKHBxCSN+nZxIMBAUiyviHx9GVnu
3B/i895Yk0lMkkN7WXdvzM8IbNvHtMc81vABzRXrzm2ywMB8gCmjQgOY5LKeQ7At
L3sU6R0ST92ugvxtCNnEbdg/5ayGkOx2mNWvciBwf0yTXzsEOY8q4D6XUfIVXrTa
8YWouWaBOgqHeR5wA///7Tmx1o6Sjo4Du1TVEFhivbMefgxrmpKg+xnykYuVMMVk
Km1YP8isSxbcWOXYrUO5YtedDW5pGdcNu1b7zao=
-----END CERTIFICATE-----
</ca>
verb 4
mute 10
cipher AES-128-CBC
auth SHA1
auth-user-pass
auth-nocache
route 192.168.3.0 255.255.255.0 vpn_gateway
route 192.168.22.0 255.255.255.0 vpn_gateway
route 192.168.33.0 255.255.255.0 vpn_gateway
route 192.168.45.0 255.255.255.0 vpn_gateway
route 192.168.76.0 255.255.255.0 vpn_gateway
dhcp-option DNS 10.0.0.254
dhcp-option DOMAIN-SEARCH meget.net
```
В разделе `<ca></ca>` - записывается содержимое ca-сертификата сгенерированного на роутере

Если требуется направлять весь трафик клиента в туннель, а не только в сторону конкретных маршрутов, необходимо вместо дериктив `route <ip> <mask> vpn_gateway` использовать параметр `redirect-gateway`