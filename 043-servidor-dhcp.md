# Servidor DHCP 01 
(Debian sem interface gráfica)
## Instalação e configuração de um Escopo

1. Interfaces de rede do servidor
- IP fixo
- Instalar o pacote do servidor DHCP:  
`apt install isc-dhcp-server`  
Alterar o arquivo /etc/network/interfaces:  
iface eth0 inet dhcp  
para: 
allow-hotplug eth0   
iface eth0 inet static  
address 192.168.10.1  
netmask 255.255.255.0  
network 192.168.10.0  
broadcast 192.168.1.255  

`ifdown eth0` derruba a placa  
`ifup eth0` sobe a placa com as novas configurações  

2. Arquivo de configuração do servidor DHCP:  
/etc/dhcp/dhcpd.conf  
descomentar a linha com `ddns-update-style none;` caso esteja comentada (com #)  
Alterar:  
option domain-name "seudominio.com";

