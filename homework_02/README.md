# Лабораторная работа<br> "Просмотр таблицы MAC-адресов коммутатора"

### Таблица адресации
| Устройство | Интерфейс | IP-адрес | Маска подсети |
| :--- | :--- | :--- | :--- |
| S1 | VLAN 1 | 192.168.1.11 | 255.255.255.0 |
| S2 | VLAN 1 | 192.168.1.12 | 255.255.255.0 |
| PC-A | NIC | 192.168.1.1 | 255.255.255.0 |
| PC-B | NIC | 192.168.1.2 | 255.255.255.0 |

## Часть 1. Создание и настройка сети
### Топология
![](files/topology.png)

Настройка S1 (для S2 аналогично, но со своими адресом `192.168.1.12`)
```
Switch>enable
Switch#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#no ip domain-lookup
Switch(config)#hostname S1
S1(config)#service password-encryption
S1(config)#enable secret class
S1(config)#interface vlan 1
S1(config-if)#ip address 192.168.1.11 255.255.255.0
S1(config-if)#no shutdown

S1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

S1(config-if)#exit
S1(config)#line console 0
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#logging synchronous
S1(config-line)#line vty 0 4
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#transport input telnet
S1(config-line)#exit
S1(config)#service password-encryption
S1(config)#exit
S1#
%SYS-5-CONFIG_I: Configured from console by console

S1#show run
Building configuration...

Current configuration : 1258 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname S1
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
!
no ip domain-lookup
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
!
interface FastEthernet0/2
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 ip address 192.168.1.11 255.255.255.0
!
!
!
!
line con 0
 password 7 0822455D0A16
 logging synchronous
 login
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
line vty 5 15
 login
!
!
!
!
end


S1#
```

## Часть 2. Изучение таблицы МАС-адресов коммутатора

### Шаг 1. МАС-адреса сетевых устройств
Введя команду `ipconfig /all` на PC-A и PC-B получаем физические адреса адаптера Ethernet:<br>
MAC-адрес компьютера PC-A: `0001.6358.62B5`<br>
MAC-адрес компьютера PC-B: `00D0.BCED.EC5D`

Подключаемся к коммутаторам S1 и S2 через консоль и вводим команду `show interface F0/1` на каждом коммутаторе.<br>
Видим статус обоих интерфейсов в состоянии: `FastEthernet0/1 is up, line protocol is up (connected)`<br>
МАС-адрес коммутатора S1 Fast Ethernet 0/1: `00e0.a36d.de01 (bia 00e0.a36d.de01)`<br>
МАС-адрес коммутатора S2 Fast Ethernet 0/1: `0001.c90a.8e01 (bia 0001.c90a.8e01)`

### Шаг 2. Таблица МАС-адресов коммутатора
Подключаемся к коммутатору S2, входим в привилегированный режим EXEC и вводим команду `show mac address-table`:
```
S2>enable
Password: 
S2#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    00e0.a36d.de01    DYNAMIC     Fa0/1
S2#
```

Сопоставление записей из таблицы<br>
• `00e0.a36d.de01` - порт `Fa0/1` - принадлежит **S1** (MAC/BIA интерфейса `FastEthernet0/1`).<br>

### Шаг 3. Очистка таблицы МАС-адресов и повторное отображение таблицы МАС-адресов
```
S2#clear mac address-table dynamic
S2#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

S2#
```

**Указаны ли в таблице МАС-адресов адреса для VLAN 1?**
> Нет, таблица пуста.

**Указаны ли другие МАС-адреса?**
> Нет, другие MAC-адреса в выводе не отображаются.
<br>

Через 10 секунд вводим команду `show mac address-table`:

```
S2#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    00e0.a36d.de01    DYNAMIC     Fa0/1
S2#
```

**Появились ли в таблице МАС-адресов новые адреса?**
> Да, новая запись появилась (00e0.a36d.de01 в VLAN 1), потому что S1 продолжает отправлять служебные L2-кадры по межкоммутаторному линку.

### Шаг 4.  Отправка эхо-запросов с компьютера PC-B устройствам в сети и просмотр таблицы МАС-адресов коммутатора
На компьютере PC-B открыл командную строку и ввел команду `arp -a`:
```
C:\>arp -a
No ARP Entries Found
C:\>
```

Не считая адресов многоадресной и широковещательной рассылки, сколько пар IP- и МАС-адресов устройств было получено через протокол ARP?
> 0

Из командной строки PC-B отправил пинг запросы на компьютер PC-A, а также коммутаторы S1 и S2:
```
C:\>ping 192.168.1.1

Pinging 192.168.1.1 with 32 bytes of data:

Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.11

Pinging 192.168.1.11 with 32 bytes of data:

Reply from 192.168.1.11: bytes=32 time<1ms TTL=255
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255
Reply from 192.168.1.11: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.12

Pinging 192.168.1.12 with 32 bytes of data:

Reply from 192.168.1.12: bytes=32 time<1ms TTL=255
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255
Reply from 192.168.1.12: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.12:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>
```

Подключившись через консоль к коммутатору S2, вводим команду `show mac address-table`:
```
S2>show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.6358.62b5    DYNAMIC     Fa0/1
   1    00d0.bced.ec5d    DYNAMIC     Fa0/18
   1    00e0.8f2b.5875    DYNAMIC     Fa0/1
   1    00e0.a36d.de01    DYNAMIC     Fa0/1
S2>
```

Добавил ли коммутатор в таблицу МАС-адресов дополнительные МАС-адреса? Если да, то какие адреса и устройства?
> Да, по сравнению с предыдущим выводом в таблице появились три новые записи:
> - 0001.6358.62b5 (Fa0/1) - PC-A;
> - 00d0.bced.ec5d (Fa0/18) - PC-B;
> - 00e0.8f2b.5875 (Fa0/1) - S1.

Вводим еще раз команду `arp -a`:
```
C:\>arp -a
  Internet Address      Physical Address      Type
  192.168.1.1           0001.6358.62b5        dynamic
  192.168.1.11          00e0.8f2b.5875        dynamic
  192.168.1.12          0060.47cc.47ea        dynamic

C:\>
```

Появились ли в ARP-кэше компьютера PC-B дополнительные записи для всех сетевых устройств, которым были отправлены эхо-запросы?
> Да, после эхо-запросов (было `No ARP Entries Found`) в кэше появились все три запрошенных узла:
> - 192.168.1.1 -> 0001.6358.62b5 (PC-A);
> - 192.168.1.11 -> 00e0.8f2b.5875 (S1);
> - 192.168.1.12 -> 0060.47cc.47ea (S2).

**Вопрос для повторения**<br>
В сетях Ethernet данные передаются на устройства по соответствующим МАС-адресам. Для этого коммутаторы и компьютеры динамически создают ARP-кэш и таблицы МАС-адресов. Если компьютеров в сети немного, эта процедура выглядит достаточно простой. Какие сложности могут возникнуть в крупных сетях?

В большой сети все упирается в шум, память и безопасность:
- **Лишний broadcast-трафик**: ARP-запросы летят всем подряд, и при тысячах устройств это начинает заметно грузить сеть.
- **Нехватка таблиц**: память у коммутаторов ограничена, записи вытесняются, и трафик чаще начинает улетать во все порты.
- **Сложно искать концы**: за одним портом или транком сидят десятки/сотни MAC-адресов, а при DHCP и виртуальных машинах быстро понять, кто есть кто, без логов трудно.
- **Уязвимости и сбои**: проще поймать ARP-спуфинг, переполнение таблицы MAC или "прыжки" адресов между портами при проблемах с топологией.

