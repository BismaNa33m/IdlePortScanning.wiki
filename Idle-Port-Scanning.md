In this Nmap scan, I used kali Linux VM as my host machine windows 7 as a zombie and windows 10 as my target machine. Before performing this experiment I disabled the firewalls of the zombie and target machine. My host machine sends SYN/ACK to the zombie (windows 7 VM) it sends back a RST and discloses its ipid. Then the target(windows 10 vm) sends SYN/ACK in response to the SYN that comes from the zombie and the zombie sends back a RST , incrementing in its ipid. The zombie’s ipid has increased by 2 and lists down the open ports. How does nmap achieve parallelism? 
It allows scanning of individual ip, ranges, and full subnets.it sends probes to many ports on the target and then checks the new ipid value of the zombie , the number of increments will expose how many target ports are open. Nmap can scan groups of up to 100 ports in parallel. 
How does nmap achieve reliability? 
It is achieved when a zombie sends packets to any unrelated machine during a scan its ipid increments, in this case, Nmap thinks that it has open ports then by parallelism if Nmap detects too many inconsistent results, it will quit and ask the user to provide a better zombie. 

![Idle Scan](https://github.com/BismaNa33m/IdlePortScanning/blob/main/idle%20final.png)



