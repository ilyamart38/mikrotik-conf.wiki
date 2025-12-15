# Введение.

Далее приводится конфигурация для настройки gre+ipsec туннеля между Mikrotik и Debian.

При этом сделаем так, что бы на стороне Mikrotik использовались только настройки IPSec по умолчанию.

Определимся с тем какие параметры мы будем использовать в настройках.

| Параметр | Значение | Пример |
| --- | --- | --- |
| Внешний ip на стороне Debian | <D_EXT_IP> | 11.11.11.11 |
| ip в gre-туннеле на стороне Debian | <D_GRE_IP> | 10.0.0.1 |
| маска ip в gre-туннеле на стороне Debian | <D_GRE_MASK> | 255.255.255.252 |
| Имя gre-интерфейса на стороне Debian | <D_GRE_IF> | gre-01 |
| Внешний ip на стороне Mikrotik | <M_EXT_IP> | 22.22.22.22 |
| маска ip в gre-туннеле на стороне Mikrotik | <M_GRE_MASK> | 30 |
| ip в gre-туннеле на стороне Mikritik | <M_GRE_IP> | 10.0.0.2 |
| Ключ шифрования IPSec | <IPSec_Secret> | SuperSecret |
| Имя gre-интерфейса на стороне Mikrotik | <M_GRE_IF> | gre-01 |
| MTU используемый в туннеле | <GRE_MTU> | 1400 |

## Параметры IPSec.

Итак, на стороне Mikrotik по умолчанию используются следующие параметры IPSec:

| Параметр | Значение |
| --- | --- |
| Версия IPSec | IKEv1 |
| Метод аутентификации | Pre-Shared Key |
| **ФАЗА 1** | |
| Hash-алгоритм 1-й фазы | sha1 |
| Алгоритм Шифрования 1-й фазы | 3des, aes-128 |
| Группа DH 1-й фазы | modp1024, modp2048 |
| IKE-Lifetime | 1d |
| DPD Interval | 8s (для v7), 120s (для v6) |
| DPD maximum failures | 4 (для v7), 5 (для v6) |
| **ФАЗА 2** | |
| Алгоритм аутентификации 2-й фазы | sha1 |
| Алгоритм шифрования 2-й фазы | aes-128cbc, aes-192cbc, aes-256cbc |
| PFS (perfect forward secrecy) | modp1024 |
| Lifetime 2-й фазы | 30m |

В дальнейшем опираясь именно на вышеперечисленные параметры будут производиться настройки IPSec на стороне Debian.

# Настройка оборудования
## Mikrotik

На стороне Mikrotik, для настройки GRE+IPSec туннеля достаточно сделать следующие настройки:

```
/interface gre
add allow-fast-path=no ipsec-secret=<IPSec_Secret> local-address=<M_EXT_IP>/<M_GRE_MASK> name=<M-GRE-IF> remote-address=<D_EXT_IP>

/ip address
add address=<M_GRE_IP> interface=<M-GRE-IF>

```

_**Само собой не забываем про настройки Firewall. **_

## Debian

Для использования IPSec устанавливаем необходимые пакеты.

```bash
sudo apt install strongswan strongswan-pki
```

Настройку интерфейса gre-туннеля, пропишем в стандартном файле `/etc/network/interfaces` добавив в конце файла следующие строки:

```
auto <D_GRE_IF>
iface <D_GRE_IF> inet static
        address <D_GRE_IP>
        netmask <D_GRE_MASK>
        mtu <GRE_MTU>
        pre-up iptunnel add <D_GRE_IF> mode gre local <D_EXT_IP> remote <M_EXT_IP> ttl 225
        up ifconfig <D_GRE_IF> multicast
        pointopoint <M_GRE_IP>
        post-down iptunnel del <D_GRE_IF>
```

Зададим ключ шифрования IPSec, в файле `/etc/ipsec.secrets`

```
<D_EXT_IP> <M_EXT_IP> : PSK <IPSec_Secret>
```

Зададим настройки IPSec для шифрования gre-трафика между между Debian и Mikrotik в файле `/etc/ipsec.conf`:

```
config setup
    charondebug="ike 2, knl 2, cfg 2, net 2"
    uniqueids=no


conn ipsec-<D_GRE_IF>

    authby=secret

    # Внешние адреса
    left=<D_EXT_IP>
    leftid=<D_EXT_IP>
    right=<M_EXT_IP>
    rightid=<M_EXT_IP>

    # Шифруем весь трафик между внешними адресами
    leftsubnet=0.0.0.0/0
    rightsubnet=0.0.0.0/0

    # Версия протокола
    keyexchange=ikev1
    auto=start

    # 1-я Фаза
    ike=aes128-sha1-modp1024!
    ikelifetime=1d
    dpddelay=8
    dpdtimeout=32
    dpdaction=restart

    # 2-я фаза
    esp=aes128-sha1!
    lifetime=30m

    # бесконечные попытки восстановления при падении туннеля
    keyingtries=%forever

    # Режим туннеля для протокола 47 (GRE)
    type=transport
    leftprotoport=gre
    rightprotoport=gre

    fragmentation=yes
    forceencaps=yes

```

Кроме того необходимо дополнительно включить несколько параметров системы для корректной работы форвардинга трафика трафика туннельного интерфейса, и работы keepalive-механизма, реализованного на Mikrotik. В файл `/etc/sysctl.conf` добавляем следующие строки:

```
net.ipv4.ip_forward=1

net.ipv4.conf.default.accept_local=1
net.ipv4.conf.all.accept_local=1
```

После сохранения файла применяем внесенные параметры командой `sysctl -p`

# (Опционально) скрипт автоматического перезапуска IPSec и логирование состояния IPSec на Debian.

**!!! В тексте скриптов необходимо так же указать свои используемые в конфигурации ip-адрес <M_GRE_IP> и имя интерфейса <D_GRE_IF> !!!**

### Вариант простого скрипта.
Скрипт `/var/scripts/check-ipsec/check-ipsec-tunnel.sh` проверяет доступность ip-адреса удаленной стороны в туннеле (адреса туннельного интерфейса на стороне Mikrotik), в случае отсутствия пинга служба ipsec принудительно перезапускается.
Скрипт логирует свои действия в файле `/var/log/ipsec-monitor.log`, кроме того в параметрах скрипта можно задать количество неудачных проверок, прежде чем произойдет перезапуск ipsec, а так же реализован процесс блокировки двойного запуска скрипта, для исключения конфликтов в запуске проверок и рестартов службы ipsec.

<details>

<summary>/var/scripts/check-ipsec/check-ipsec-tunnel.sh</summary>

```bash
#!/bin/bash

# Конфигурация
TARGET_IP="<M_GRE_IP>"
PING_COUNT=3
PING_TIMEOUT=2
MAX_FAILURES=3
COOLDOWN_FILE="/tmp/ipsec_cooldown"
LOG_FILE="/var/log/ipsec-monitor.log"
LOCK_FILE="/tmp/check-ipsec-tunnel.lock"

# Функция логирования
log_message() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> "$LOG_FILE"
    logger -t ipsec-monitor "$1"
}

# Проверка, что скрипт уже не запущен
if [ -f "$LOCK_FILE" ]; then
    PID=$(cat "$LOCK_FILE")
    if kill -0 "$PID" 2>/dev/null; then
        log_message "Скрипт уже запущен (PID: $PID). Выход."
        exit 1
    else
        echo $$ > "$LOCK_FILE"
    fi
else
    echo $$ > "$LOCK_FILE"
fi

# Функция очистки при выходе
cleanup() {
    rm -f "$LOCK_FILE"
    exit
}
trap cleanup EXIT

# Проверяем, не в режиме ожидания ли мы
if [ -f "$COOLDOWN_FILE" ]; then
    COOLDOWN_TIME=$(cat "$COOLDOWN_FILE")
    CURRENT_TIME=$(date +%s)
    if [ "$CURRENT_TIME" -lt "$COOLDOWN_TIME" ]; then
        REMAINING=$((COOLDOWN_TIME - CURRENT_TIME))
        log_message "В режиме ожидания. До следующей проверки: ${REMAINING} сек."
        exit 0
    else
        rm -f "$COOLDOWN_FILE"
    fi
fi

# Проверка доступности целевого IP
log_message "Проверяем доступность $TARGET_IP..."
if ping -c "$PING_COUNT" -W "$PING_TIMEOUT" "$TARGET_IP" > /dev/null 2>&1; then
    log_message "✅ $TARGET_IP доступен"
    
    # Проверяем статус IPsec туннеля дополнительно
    if /usr/sbin/ipsec status 2>/dev/null | grep -q "INSTALLED"; then
        #echo "ok"
        log_message "✅ IPsec туннель активен"
        # Сбрасываем счетчик сбоев если он есть
        rm -f /tmp/ipsec_failure_count
    else
        #echo "neok"
        log_message "⚠️ IPsec туннель неактивен, но ping проходит"
    fi
    
    exit 0
else
    log_message "❌ $TARGET_IP недоступен"
    
    # Увеличиваем счетчик сбоев
    FAILURE_COUNT_FILE="/tmp/ipsec_failure_count"
    if [ -f "$FAILURE_COUNT_FILE" ]; then
        FAILURE_COUNT=$(cat "$FAILURE_COUNT_FILE")
    else
        FAILURE_COUNT=0
    fi
    
    FAILURE_COUNT=$((FAILURE_COUNT + 1))
    echo "$FAILURE_COUNT" > "$FAILURE_COUNT_FILE"
    
    log_message "Счетчик сбоев: $FAILURE_COUNT из $MAX_FAILURES"
    
    # Если достигли лимита сбоев - перезапускаем IPsec
    if [ "$FAILURE_COUNT" -ge "$MAX_FAILURES" ]; then
        log_message " Достигнут лимит сбоев. Перезапускаем IPsec..."
        
        # Перезапускаем strongSwan
        #if systemctl restart strongswan 2>/dev/null || service strongswan restart 2>/dev/null; then
        /usr/sbin/ipsec restart 2>> "$LOG_FILE"
        log_message "✅ IPsec перезапущен"
        sleep 5
        
        # Проверяем, восстановился ли туннель
        if ping -c 2 -W 2 "$TARGET_IP" > /dev/null 2>&1; then
            log_message "✅ Туннель восстановлен после перезапуска"
        else
            log_message "⚠️ Туннель не восстановился. Пробуем полный перезапуск..."
            
            # Полный перезапуск с очисткой
            /usr/sbin/ipsec stop 2>/dev/null
            sleep 2
            /usr/sbin/ipsec start 2>/dev/null
            sleep 5
        fi
        
        # Активируем режим ожидания на 5 минут
        COOLDOWN_END=$(( $(date +%s) + 300 ))
        echo "$COOLDOWN_END" > "$COOLDOWN_FILE"
        
        #else
        #    log_message "❌ Не удалось перезапустить StrongSwan"
        #fi
        
        # Сбрасываем счетчик сбоев
        rm -f "$FAILURE_COUNT_FILE"
    fi
    
    exit 1
fi
```

</details>

### Вариант немного сложнее.
Скрипт `/var/scripts/check-ipsec/check-ipsec-tunnel-advanced.sh` более подробно проверяет доступность ip-адреса удаленной стороны в туннеле (адреса туннельного интерфейса на стороне Mikrotik) и состояние самого туннеля IPSec. В случае обнаружения проблем с доступностью удаленной стороны служба ipsec, так же, принудительно перезапускается.
Скрипт логирует свои действия в файле `/var/log/ipsec-monitor-advanced.log`.



<details>

<summary>/var/scripts/check-ipsec/check-ipsec-tunnel-advanced.sh</summary>

```bash
STATUS_FILE="/tmp/ipsec-status.txt"

log_message() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> "$LOG_FILE"
}

check_tunnel() {
    # Проверка 1: Ping
    log_message "=== Начало проверки туннеля ==="
    log_message "1. Проверка ping до $TARGET_IP..."
    if ping -c 3 -W 2 "$TARGET_IP" > /dev/null 2>&1; then
        log_message "   ✅ Ping успешен"
        PING_OK=1
    else
        log_message "   ❌ Ping не удался"
        PING_OK=0
    fi
    
    # Проверка 2: Статус IPsec
    log_message "2. Проверка статуса IPsec..."
    /usr/sbin/ipsec status > "$STATUS_FILE" 2>&1
    
    if grep -q "INSTALLED" "$STATUS_FILE"; then
        log_message "   ✅ IPsec туннель установлен"
        IPSEC_OK=1
    else
        log_message "   ❌ IPsec туннель не установлен"
        IPSEC_OK=0
    fi
    
    # Проверка 3: Состояние xfrm
    log_message "3. Проверка состояния xfrm..."
    ip xfrm state | head -5 > "$STATUS_FILE"
    if [ -s "$STATUS_FILE" ]; then
        log_message "   ✅ XFRM состояния существуют"
        XFRM_OK=1
    else
        log_message "   ❌ Нет XFRM состояний"
        XFRM_OK=0
    fi
    
    # Проверка 4: GRE интерфейс
    log_message "4. Проверка GRE интерфейса..."
    if ip link show <D_GRE_IF> 2>/dev/null | grep -q "UP"; then
        log_message "   ✅ GRE интерфейс активен"
        GRE_OK=1
    else
        log_message "   ❌ GRE интерфейс неактивен"
        GRE_OK=0
    fi
    
    # Анализ результатов
    if [ "$PING_OK" -eq 0 ]; then
        log_message "=== Проблема обнаружена ==="
        
        if [ "$IPSEC_OK" -eq 0 ]; then
            log_message "Проблема: IPsec туннель не установлен"
            return 2
        elif [ "$GRE_OK" -eq 0 ]; then
            log_message "Проблема: GRE интерфейс неактивен"
            return 3
        else
            log_message "Проблема: Неизвестная причина (все службы работают, но ping не проходит)"
            return 4
        fi
    else
        log_message "=== Все проверки пройдены успешно ==="
        return 0
    fi
}

restart_services() {
    local REASON=$1
    log_message "=== Перезапуск служб: $REASON ==="
    
    # Сохраняем текущую конфигурацию
    log_message "Текущий статус перед перезапуском:"
    /usr/sbin/ipsec status >> "$LOG_FILE" 2>&1
    ip link show <D_GRE_IF> >> "$LOG_FILE" 2>&1
    
    # Останавливаем службы
    log_message "1. Остановка IPsec..."
    /usr/sbin/ipsec stop >> "$LOG_FILE" 2>&1
    sleep 2
    
    # Очищаем состояния
    log_message "2. Очистка состояний xfrm..."
    ip xfrm state flush 2>/dev/null
    ip xfrm policy flush 2>/dev/null
    
    # Запускаем службы
    log_message "3. Запуск IPsec..."
    /usr/sbin/ipsec start >> "$LOG_FILE" 2>&1
    sleep 5
    
    # Проверяем GRE интерфейс
    log_message "4. Проверка GRE интерфейса..."
    if ! ip link show <D_GRE_IF> 2>/dev/null | grep -q "UP"; then
        log_message "   Перезапуск GRE интерфейса..."
        ip link set <D_GRE_IF> down 2>/dev/null
        sleep 1
        ip link set <D_GRE_IF> up 2>/dev/null
    fi
    
    log_message "=== Перезапуск завершен ==="
}

# Основная логика
check_tunnel
RESULT=$?

case $RESULT in
    0)
        # Все OK
        exit 0
        ;;
    2|3|4)
        # Проблема, требующая перезапуска
        restart_services "Код ошибки: $RESULT"
        
        # Ждем и проверяем
        sleep 10
        check_tunnel
        FINAL_RESULT=$?
        
        if [ "$FINAL_RESULT" -eq 0 ]; then
            log_message "✅ Туннель восстановлен после перезапуска"
        else
            log_message "❌ Туннель не восстановился. Требуется ручное вмешательство"
        fi
        ;;
    *)
        log_message "Неизвестный результат проверки: $RESULT"
        ;;
esac

rm -f "$STATUS_FILE"
```

</details>

### Настройка CRON.

Добавляем запуск скрипта(-ов) в cron `sudo crontab -e`, и очистку логов.

```
#Проверка IPsec
# Проверка IPsec туннеля каждую минуту
*    * * * * /var/scripts/check-ipsec/check-ipsec-tunnel.sh
# Расширенная проверка каждые 15 минут
*/15 * * * * /var/scripts/check-ipsec/check-ipsec-tunnel-advanced.sh

# Очистка старых логов каждый день
0    2 * * * find /var/log/ipsec-monitor*.log -mtime +7 -delete

```

