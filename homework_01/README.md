# Лабораторная работа "Базовая настройка коммутатора"

## Методичка
- **[Топология](#топология)**
- **[Задачи](#задачи)**
- **[Общие сведения/сценарий](#общие-сведениясценарий)**
- **[Необходимые ресурсы](#необходимые-ресурсы)**
- **[Часть 1. Создание сети и проверка настроек коммутатора по умолчанию](#часть-1-создание-сети-и-проверка-настроек-коммутатора-по-умолчанию)**
  - [Шаг 1. Создайте сеть согласно топологии.](#шаг-1-создайте-сеть-согласно-топологии)
  - [Шаг 2. Проверьте настройки коммутатора по умолчанию.](#шаг-2-проверьте-настройки-коммутатора-по-умолчанию)
- **[Часть 2. Настройка базовых параметров сетевых устройств](#часть-2-настройка-базовых-параметров-сетевых-устройств)**
  - [Шаг 1. Настройте базовые параметры коммутатора.](#шаг-1-настройте-базовые-параметры-коммутатора)
  - [Шаг 2. Настройте IP-адрес на компьютере PC-A.](#шаг-2-настройте-ip-адрес-на-компьютере-pc-a)
- **[Часть 3. Проверка сетевых подключений](#часть-3-проверка-сетевых-подключений)**
  - [Шаг 1. Отобразите конфигурацию коммутатора.](#шаг-1-отобразите-конфигурацию-коммутатора)
  - [Шаг 2. Протестируйте сквозное соединение, отправив эхо-запрос.](#шаг-2-протестируйте-сквозное-соединение-отправив-эхо-запрос)
- **[Вопросы для повторения](#вопросы-для-повторения)**
- **[Приложение А. Инициализация и перезагрузка коммутатора](#приложение-а-инициализация-и-перезагрузка-коммутатора)**
- **[Решение задач](#решение-задач)**

---

### Топология
![](files/topology.png)

### Таблица адресации
|**Устройство**|**Интерфейс**|**IP-адрес / префикс**|
|-|-|-|
|S1|VLAN 1|192.168.1.2 /24|
|PC-A|NIC|192.168.1.10 /24|

### Задачи
**Часть 1. Проверка конфигурации коммутатора по умолчанию**<br>
**Часть 2. Создание сети и настройка основных параметров устройства**<br>
&emsp;• Настройте базовые параметры коммутатора.<br>
&emsp;• Настройте IP-адрес для ПК.<br>
**Часть 3. Проверка сетевых подключений**<br>
&emsp;• Отобразите конфигурацию устройства.<br>
&emsp;• Протестируйте сквозное соединение, отправив эхо-запрос.<br>
&emsp;• Протестируйте возможности удаленного управления с помощью Telnet.

### Общие сведения/сценарий
На коммутаторах Cisco можно настроить особый IP-адрес, который называют виртуальным интерфейсом коммутатора (SVI). SVI или адрес управления можно использовать для удаленного доступа к коммутатору в целях отображения или настройки параметров. Если для SVI сети VLAN 1 назначен IP-адрес, то по умолчанию все порты в сети VLAN 1 имеют доступ к IP-адресу управления SVI.

В ходе данной лабораторной работы вам предстоит построить простую топологию, используя Ethernet-кабель локальной сети, и получить доступ к коммутатору Cisco, используя консольное подключение и методы удаленного доступа. Перед настройкой базовых параметров коммутатора нужно проверить настройки коммутатора по умолчанию. В число таких основных параметров коммутации входят имя устройства, описание интерфейса, локальные пароли, объявление дня (MOTD), IP-адрес и статический MAC-адрес. Необходимо также показать использование IP-адреса управления для удаленного управления коммутатором. Топология включает один коммутатор и один узел с использованием только портов Ethernet и консольных портов.

**Примечание.** В лабораторной работе используются коммутаторы Cisco Catalyst 2960s с операционной системой Cisco IOS 15.2(2) (образ lanbasek9). Допускается использование других моделей коммутаторов и других версий Cisco IOS. В зависимости от модели устройства и версии Cisco IOS доступные команды и результаты их выполнения могут отличаться от тех, которые показаны в лабораторных работах.

**Примечание:** Убедитесь, что все настройки коммутатора удалены и загрузочная конфигурация отсутствует. Если вы не уверены, обратитесь к инструктору. Процедура инициализации и перезагрузки коммутатора описана в приложении А.

### Необходимые ресурсы
* 1 коммутатор (Cisco 2960 с ПО Cisco IOS версии 15.2(2) с образом lanbasek9 или аналогичная модель)
* 1 ПК (под управлением Windows с программой эмуляции терминала, например, Tera Term)
* 1 консольный кабель для настройки устройства на базе Cisco IOS через консольный порт.
* 1 кабель Ethernet, как показано в топологии.

---

## Часть 1. Создание сети и проверка настроек коммутатора по умолчанию
В первой части лабораторной работы вам предстоит настроить топологию сети и проверить настройку коммутатора по умолчанию.

### Шаг 1. Создайте сеть согласно топологии.
<ol type="a">
  <li>Подсоедините консольный кабель, как показано в топологии. На данном этапе не подключайте кабель Ethernet компьютера PC-A.<br>
    <b>Примечание.</b> При использовании Netlab отключите интерфейс F0/6 на коммутаторе S1. Это имеет такой же эффект, как отсоединение компьютера PC-A от коммутатора S1.</li>
  <li>Установите консольное подключение к коммутатору с компьютера PC-A с помощью Tera Term или другой программы эмуляции терминала.</li>
</ol>

**Вопрос:** Почему нужно использовать консольное подключение для первоначальной настройки коммутатора? Почему нельзя подключиться к коммутатору через Telnet или SSH?
> У нового коммутатора отсутствуют сетевые параметры, необходимые для удаленного подключения по сети.
> Подключиться по Telnet или SSH невозможно по причинам:
> * Отсутствует IP-адрес управления (SVI).
> * Не настроены линии VTY и аутентификация.
> * Не сгенерированы криптографические ключи для SSH.

### Шаг 2. Проверьте настройки коммутатора по умолчанию.
На данном этапе вам нужно проверить такие параметры коммутатора по умолчанию, как текущие настройки коммутатора, данные IOS, свойства интерфейса, сведения о VLAN и флеш-память.

Все команды IOS коммутатора можно выполнять из привилегированного режима. Доступ к привилегированному режиму нужно ограничить с помощью пароля, чтобы предотвратить неавторизованное использование устройства — через этот режим можно получить прямой доступ к режиму глобальной конфигурации и командам, используемым для настройки рабочих параметров. Пароли можно будет настроить чуть позже.

К привилегированному набору команд относятся команды пользовательского режима, а также команда `configure`, при помощи которой выполняется доступ к остальным командным режимам. Введите команду `enable`, чтобы войти в привилегированный режим EXEC.

<ol type="a">
  <li>
    <p>Предположим, что коммутатор не имеет файла конфигурации, сохраненного в энергонезависимой памяти (NVRAM). Консольное подключение к коммутатору с помощью Tera Term или другой программы эмуляции терминала предоставит доступ к командной строке пользовательского режима EXEC в виде <code>Switch&gt;</code>. Введите команду <code>enable</code>, чтобы войти в привилегированный режим EXEC.</p>
    <p>Обратите внимание, что измененная в конфигурации строка будет отражать привилегированный режим EXEC.</p>
    <p>Убедитесь, что на коммутаторе находится пустой файл конфигурации по умолчанию, с помощью команды <code>show running-config</code> привилегированного режима EXEC. Если конфигурационный файл был предварительно сохранен, его нужно удалить. В зависимости от модели коммутатора и версии IOS ваша конфигурация может слегка отличаться. Тем не менее, настроенных паролей или IP-адресов в конфигурации быть не должно. Выполните очистку настроек и перезагрузите коммутатор, если ваш коммутатор имеет настройки, отличные от настроек по умолчанию.</p>
  </li>
  
  <li>
    <b>Изучите текущий файл running configuration.</b><br>
    Сколько интерфейсов FastEthernet имеется на коммутаторе 2960?<br>
    <blockquote>24 интерфейса (перечислены от interface FastEthernet0/1 до interface FastEthernet0/24)</blockquote>
    Сколько интерфейсов Gigabit Ethernet имеется на коммутаторе 2960?<br>
    <blockquote>2 интерфейса (interface GigabitEthernet0/1 и interface GigabitEthernet0/2)</blockquote>
    Каков диапазон значений, отображаемых в vty-линиях?
    <blockquote>Два диапазона, 16 виртуальных терминальных линий:
    <pre><code>line vty 0 4
line vty 5 15</code></pre></blockquote>
  </li>
  
  <li>
    <b>Изучите файл загрузочной конфигурации (startup configuration), который содержится в энергонезависимом ОЗУ (NVRAM).</b><br>
    Почему появляется это сообщение?
    <blockquote><pre><code>Switch#show startup-config
startup-config is not present</code></pre>
    Это стандартное состояние для нового устройства, когда конфигурация еще ни разу не сохранялась</blockquote>
  </li>
  
  <li>
    <b>Изучите характеристики SVI для VLAN 1.</b><br>
    Назначен ли IP-адрес сети VLAN 1?<br>
    Данный интерфейс включен?
    <blockquote><pre><code>Switch#show interface vlan 1
Vlan1 is administratively down, line protocol is down
  Hardware is CPU Interface, address is 0050.0f6c.125b (bia 0050.0f6c.125b)
  MTU 1500 bytes, BW 100000 Kbit, DLY 1000000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 21:40:21, output never, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     1682 packets input, 530955 bytes, 0 no buffer
     Received 0 broadcasts (0 IP multicast)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     563859 packets output, 0 bytes, 0 underruns
     0 output errors, 23 interface resets
     0 output buffer failures, 0 output buffers swapped out</code></pre>
    IP-адрес сети VLAN 1 не назначен.<br>
    Интерфейс выключен:
    <pre><code>Vlan1 is administratively down, line protocol is down</code></pre></blockquote>
  </li>
  
  <li>
    <b>Изучите IP-свойства интерфейса SVI сети VLAN 1.</b><br>
    Какие выходные данные вы видите?
    <blockquote><pre><code>Switch#show ip interface vlan 1
Vlan1 is administratively down, line protocol is down
  Internet protocol processing disabled</code></pre>
    Интерфейс VLAN 1 административно выключен и маршрутизация на нем не активна</blockquote>
  </li>
  
<li>
    <b>Подсоедините кабель Ethernet компьютера PC-A к порту 6 на коммутаторе и изучите IP-свойства интерфейса SVI сети VLAN 1. Дождитесь согласования параметров скорости и дуплекса между коммутатором и ПК.</b><br>
    Какие выходные данные вы видите?
    <blockquote>
      <img src="files/12f_Fa06.png" alt="Топология подключения PC-A к порту Fa0/6">
      <pre><code>Switch#show ip interface vlan 1
Vlan1 is administratively down, line protocol is down
Internet protocol processing disabled</code></pre>
      Виртуальный интерфейс управления SVI VLAN1 находится в состоянии административного отключения, пока интерфейс не будет принудительно включен командой <code>no shutdown</code>, он остается в статусе <code>administratively down</code>.
    </blockquote>
  </li>
  
  <li>
    <b>Изучите сведения о версии ОС Cisco IOS на коммутаторе.</b><br>
    Под управлением какой версии ОС Cisco IOS работает коммутатор?<br>
    Как называется файл образа системы?
    <blockquote>
      При помощи команды <code>show version</code> получены данные:
      <pre><code>Version 15.0(2)SE4
System image file is "flash:c2960-lanbasek9-mz.150-2.SE4.bin"</code></pre>
    </blockquote>
  </li>
  
  <li>
    <b>Изучите свойства по умолчанию интерфейса FastEthernet, который используется компьютером PC-A.</b><br>
    <pre><code>Switch# show interface f0/6</code></pre>
    Интерфейс включен или выключен?<br>
    Что нужно сделать, чтобы включить интерфейс?
    <blockquote>
      <pre><code>Switch#show interface f0/6
FastEthernet0/6 is up, line protocol is up (connected)</code></pre>
      Интерфейс включен. Для активации интерфейса достаточно подключить кабель к PC. Если бы порт был принудительно отключен командой <code>shutdown</code>, для его включения потребовалось бы перейти в режим настройки интерфейса <code>interface f0/6</code> и выполнить команду <code>no shutdown</code>.
    </blockquote>
  </li>
  
  <li>
    <b>Изучите флеш-память.</b><br>
    Выполните одну из следующих команд, чтобы изучить содержимое флеш-каталога.<br>
    <pre><code>Switch# show flash 
Switch# dir flash:</code></pre>
      В конце имени файла указано расширение, например <code>.bin</code>. Каталоги не имеют расширения файла.<br>
      Какое имя присвоено образу Cisco IOS?
    <blockquote>

```
Switch#show flash 
Directory of flash:/

    1  -rw-     4670455           <no date>  2960-lanbasek9-mz.150-2.SE4.bin

64016384 bytes total (59345929 bytes free)
```
Образу Cisco IOS присвоено имя <code>2960-lanbasek9-mz.150-2.SE4.bin</code>
    </blockquote>
  </li>
</ol>

---

## Часть 2. Настройка базовых параметров сетевых устройств
Во второй части необходимо будет настроить основные параметры коммутатора и компьютера.

### Шаг 1. Настройте базовые параметры коммутатора.
<ol type="a">
  <li>
    В режиме глобальной конфигурации скопируйте следующие базовые параметры конфигурации и вставьте их в файл на коммутаторе S1.

```
no ip domain-lookup
hostname S1
service password-encryption
enable secret class
banner motd #
Unauthorized access is strictly prohibited. #
```
<blockquote>

```
Switch#configure terminal
Enter configuration commands, one per line. End with CNTL/Z.
Switch(config)#no ip domain-lookup
Switch(config)#hostname S1
S1(config)#service password-encryption
S1(config)#enable secret class
S1(config)#banner motd #
Enter TEXT message. End with the character '#'.
*******************************
*   AUTHORIZED ACCESS ONLY!   *
*******************************#
```
</blockquote>
  </li>
  
  <li>
    Назначьте IP-адрес интерфейсу SVI на коммутаторе. Благодаря этому вы получите возможность удаленного управления коммутатором.<br>
    Прежде чем вы сможете управлять коммутатором S1 удаленно с компьютера PC-A, коммутатору нужно назначить IP-адрес. Согласно конфигурации по умолчанию коммутатором можно управлять через VLAN 1.
<blockquote>

```
S1#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#interface vlan 1
S1(config-if)#ip address 192.168.1.2 255.255.255.0
S1(config-if)#no shutdown

S1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

S1(config-if)#
```
Проверка:

```
S1#show ip interface brief | include Interface|Vlan1
Interface              IP-Address      OK? Method Status                Protocol 
Vlan1                  192.168.1.2     YES manual up                    up
```
</blockquote> 
  </li>
  
  <li>
    Доступ через порт консоли также следует ограничить с помощью пароля. Используйте <code>cisco</code> в качестве пароля для входа в консоль в этом задании. Конфигурация по умолчанию разрешает все консольные подключения без пароля. Чтобы консольные сообщения не прерывали выполнение команд, используйте параметр <code>logging synchronous</code>.

```
S1(config)# line con 0
S1(config-line)# logging synchronous
```
<blockquote>

```
S1#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#line console 0
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#logging synchronous
S1(config-line)#
```
</blockquote> 
  </li>
  
  <li>
    Настройте каналы виртуального соединения для удаленного управления (vty), чтобы коммутатор разрешил доступ через Telnet. Если не настроить пароль VTY, будет невозможно подключиться к коммутатору по протоколу Telnet.
<blockquote>

```
S1(config-line)#line vty 0 4
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#transport input telnet
S1(config-line)#exit
S1(config)#service password-encryption
S1(config)#
```
</blockquote>
    Для чего нужна команда <code>login</code>?
<blockquote>
Команда <code>login</code> включает проверку пароля при подключении к линии
</blockquote>
  </li>
</ol>

### Шаг 2. Настройте IP-адрес на компьютере PC-A.
Назначьте компьютеру IP-адрес и маску подсети в соответствии с таблицей адресации.
<blockquote>

```
C:\>ipconfig

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Link-local IPv6 Address.........: FE80::2D0:FFFF:FE6B:582A
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     0.0.0.0

Bluetooth Connection:

   Connection-specific DNS Suffix..: 
   Link-local IPv6 Address.........: ::
   IPv6 Address....................: ::
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: ::
                                     0.0.0.0

C:\>
```
</blockquote>

---

## Часть 3. Проверка сетевых подключений
В третьей части лабораторной работы вам предстоит проверить и задокументировать конфигурацию коммутатора, протестировать сквозное соединение между компьютером PC-A и коммутатором S1, а также протестировать возможность удаленного управления коммутатором.

### Шаг 1. Отобразите конфигурацию коммутатора.
Используйте консольное подключение на компьютере PC-A для отображения и проверки конфигурации коммутатора. Команда `show run` позволяет постранично отобразить всю текущую конфигурацию. Для пролистывания используйте клавишу пробела.

Пример конфигурации приведен ниже. Параметры, которые вы настроили, выделены желтым. Другие параметры конфигурации — значения IOS по умолчанию.

<table>
  <tr>
    <td>
      <details>
        <summary><b>Спойлер: Пример конфигурации</b></summary>
<pre>
S1# show run
Building configuration...
 
Current configuration : 2206 bytes
!
version 15.2
no service pad
service timestamps debug datetime msec
service timestamps log datetime msec
<mark>service password-encryption</mark>
!
<mark>hostname S1</mark>
!
boot-start-marker
boot-end-marker
!
<mark>enable secret 5 $1$mtvC$6NC.1VKr3p6bj7YGE.jNg0</mark>
!
no aaa new-model
system mtu routing 1500 
!
!
<mark>no ip domain-lookup</mark>
!
&lt;output omitted&gt;
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
<mark>interface Vlan1
 ip address 192.168.1.2 255.255.255.0</mark>
!
ip http server
ip http secure-server
!
<mark>banner motd ^C
Unauthorized access is strictly prohibited. ^C</mark>
!
line con 0
 <mark>password 7 00071A150754
 logging synchronous
 login</mark>
line vty 0 4
 <mark>password 7 121A0C041104
 login</mark>
line vty 5 15
 <mark>password 7 121A0C041104
 login</mark>
!
end
</pre>
      </details>
    </td>
  </tr>
</table>

<blockquote>
  Выгрузка текущей конфигурации коммутатора командой <code>show run</code>
<table>
  <tr>
    <td>
      <details>
        <summary><b>Спойлер: Текущая конфигурация</b></summary>
        
```
S1#show run
Building configuration...
 
Current configuration : 1368 bytes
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
 ip address 192.168.1.2 255.255.255.0
!
banner motd ^C
*******************************
*   AUTHORIZED ACCESS ONLY!   *
*******************************^C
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

</details>
</td>
</tr>
</table>
</blockquote>

### Шаг 2. Протестируйте сквозное соединение, отправив эхо-запрос.
1. В командной строке компьютера PC-A с помощью утилиты ping проверьте связь сначала с адресом PC-A.
```
C:\> ping 192.168.1.10
```
<blockquote>
  
```
C:\>ping 192.168.1.10

Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time=4ms TTL=128
Reply from 192.168.1.10: bytes=32 time=3ms TTL=128
Reply from 192.168.1.10: bytes=32 time=3ms TTL=128
Reply from 192.168.1.10: bytes=32 time=3ms TTL=128

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 3ms, Maximum = 4ms, Average = 3ms

C:\>
```
</blockquote>

2. Из командной строки компьютера PC-A отправьте эхо-запрос на административный адрес интерфейса SVI коммутатора S1.
```
C:\> ping 192.168.1.2
```
<blockquote>
  
```
C:\>ping 192.168.1.2

Pinging 192.168.1.2 with 32 bytes of data:

Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>
```
</blockquote>

Если эхо-запрос не удается, найдите и устраните неполадки базовых настроек устройства. Проверьте как физические кабели, так и логическую адресацию.

### Шаг 3. Проверьте удаленное управление коммутатором S1.
После этого используйте удаленный доступ к устройству с помощью Telnet. В этой лабораторной работе устройства PC-A и S1 расположены рядом. В производственной сети коммутатор может находиться в коммутационном шкафу на последнем этаже, в то время как административный компьютер находится на первом этаже. На данном этапе вам предстоит использовать Telnet для удаленного доступа к коммутатору S1 через его административный адрес SVI. Telnet — это не безопасный протокол, но вы можете использовать его для проверки удаленного доступа. В случае с Telnet вся информация, включая пароли и команды, отправляется через сеанс в незашифрованном виде. В последующих лабораторных работах вы будете использовать протокол SSH для удаленного доступа к сетевым устройствам.
1. Откройте Tera Term или другую программу эмуляции терминала с возможностью Telnet.
2. Выберите сервер Telnet и укажите адрес управления SVI для подключения к S1.  Пароль: `cisco`.
3. После ввода пароля `cisco` вы окажетесь в командной строке пользовательского режима. Для перехода в исполнительский режим EXEC введите команду `enable` и используйте секретный пароль `class`.
4. Сохраните конфигурацию.
5. Чтобы завершить сеанс Telnet, введите `exit`.

<blockquote>
<img src="files/3_3_remote_control.png" alt="Remote control">

```
C:\> telnet 192.168.1.2
Trying 192.168.1.2 ...Open
*******************************
*   AUTHORIZED ACCESS ONLY!   *
*******************************


User Access Verification

Password: 
S1>enable
Password: 
S1#copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
S1#exit

[Connection to 192.168.1.2 closed by foreign host]
C:\>
```
</blockquote>

## Вопросы для повторения
1. Зачем необходимо настраивать пароль VTY для коммутатора?
<blockquote>
  Чтобы защитить удаленный доступ к коммутатору по сети. Без настроенного пароля линии VTY по умолчанию блокируют любые попытки удаленного подключения.
</blockquote>
2. Что нужно сделать, чтобы пароли не отправлялись в незашифрованном виде?
<blockquote>
  Включить шифрование паролей с помощью команды <code>service password-encryption</code> в режиме глобальной конфигурации, а для привилегированного режима использовать команду <code>enable secret</code>.
</blockquote>

## Приложение А. Инициализация и перезагрузка коммутатора
a.	Подключитесь к коммутатору с помощью консоли и войдите в привилегированный режим EXEC.
```
Switch> enable
Switch#
```

b.	Воспользуйтесь командой `show flash`, чтобы определить, были ли созданы сети VLAN на коммутаторе.
```
Switch# show flash
```
Каталог flash:/
```
    2 -rwx 1919 Mar 1 1993 00:06:33 +00:00 private-config.text
    3 -rwx 1632 Mar 1 1993 00:06:33 +00:00 config.text
    4 -rwx 13336 Mar 1 1993 00:06:33 +00:00 multiple-fs
    5 -rwx 11607161 Mar 1 1993 02:37:06 +00:00 c2960-lanbasek9-mz.150-2.SE.bin
    6 -rwx 616 Mar 1 1993 00:07:13 +00:00 vlan.dat
```
всего 32514048 байтов (свободно 20886528 байта)

c.	Если во флеш-памяти обнаружен файл `vlan.dat`, удалите его.
```
Switch# delete vlan.dat
Delete filename [vlan.dat]?
```

d.	Появится запрос о проверке имени файла. Если вы ввели имя правильно, нажмите клавишу Enter. В противном случае вы можете изменить имя файла.
Будет предложено подтвердить удаление этого файла. Нажмите клавишу Enter для подтверждения.
```
Delete flash:/vlan.dat? [confirm]
Switch#
```

e.	Введите команду `erase startup-config`, чтобы удалить файл загрузочной конфигурации из NVRAM. Появится запрос об удалении конфигурационного файла. Нажмите клавишу Enter для подтверждения.
```
Switch# erase startup-config
Erasing the nvram filesystem will remove all configuration files! Продолжить? [confirm]
[OK]
Erase of nvram: complete
Switch#
```

f.	Перезагрузите коммутатор, чтобы удалить устаревшую информацию о конфигурации из памяти. Затем появится запрос на подтверждение перезагрузки коммутатора. Нажмите клавишу Enter, чтобы продолжить.
```
Switch# reload
Proceed with reload? (Команда reload запускается на активном модуле, будет перезагружен весь стек. Продолжить ее выполнение?) [confirm]
```
Примечание. До перезагрузки коммутатора может появиться запрос о сохранении текущей конфигурации. Чтобы ответить, введите `no` и нажмите клавишу Enter.
```
System configuration has been modified. Save? [yes/no]: no
```

g.	После перезагрузки коммутатора появится запрос о входе в диалоговое окно начальной конфигурации. Чтобы ответить, введите `no` и нажмите клавишу Enter.

---

## Решение задач
