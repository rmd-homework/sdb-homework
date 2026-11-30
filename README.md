# Домашнее задание к занятию "`Уязвимости и атаки на информационные системы`" - `Рудковский М.Д.`
---

### Задание 1
---
![1](https://github.com/rmd-homework/sdb-homework/blob/main/img/1.png)
---
https://www.exploit-db.com/exploits/17491?utm_source
---
https://www.exploit-db.com/exploits/16922?utm_source
---
https://www.exploit-db.com/exploits/16320?utm_source
---
### Задание 2
---
Режим SYN Scan предполагает отправку TCP-пакетов с установленным флагом SYN. Если порт открыт сервер отвечает
пакетом SYN/ACK. Если порт закрыт, сервер отправляет RST. При этом полноценное TCP-соединение не устанавливается.
---
![5](https://github.com/rmd-homework/sdb-homework/blob/main/img/5.png)
При FIN Scan отправляются TCP-пакеты с установленным флагом FIN. На закрытые порты сервер отвечает RST, а
на открытые порты, как правило, не отвечает.
---
![2](https://github.com/rmd-homework/sdb-homework/blob/main/img/2.png)
При Xmas Scan отправляются TCP-пакеты с установленными флагами FIN, PSH и URG. Реакция сервера аналогична FIN
сканированию: закрытые порты отвечают RST, а открытые обычно не отправляют ответа.
---
![3](https://github.com/rmd-homework/sdb-homework/blob/main/img/3.png)
UDP Scan отличается тем, что использует протокол UDP, не требующий предварительного установления соединения.
Если порт открыт, сервер может отправить UDP-ответ. Если порт закрыт, обычно возвращается ICMP-сообщение 
Destination Unreachable с кодом Port Unreachable. При отсутствии ответа порт определяется как открытый или 
фильтруемый.
---
![4](https://github.com/rmd-homework/sdb-homework/blob/main/img/4.png)


