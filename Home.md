# Comandos:
## Criar topologia
### DoS
#### Criar topologia
sudo python l2_dos.py
#### Controlador
sudo controller --max-idle=permanent ptcp:
#### Ataque
##### h1
hping3 --flood --rand-source 10.0.0.2 --icmp& sleep 300; killall -9 hping3
##### h2
tcpdump icmp -i h2-eth0 -w h2-permanent-log
##### s1
tcpdump icmp -i s1-eth1 -w s1-permanent-log

### Vazamento de Informações
sudo mn --custom information_leak_topology.py --topo information-leak-topology --mac --link=tc --controller remote --switch ovsk

## Executar controlador do tutorial
./pox.py log.level --DEBUG misc.of_tutorial

## Executar controlador agregador
./pox,py log.level --DEBUG forwarding.l3_aggregating

controller --max-idle=permanent ptcp:

## Mostrar os fluxos
sudo ovs-ofctl dump-flows s1
## Mostrar os fluxos agregados
sudo ovs-ofctl dump-aggregate s1

## TCPDump
tcpdump -i #hw-addres -w #log_file
### h2
tcpdump icmp -i h2-eth0 -w h2-permanent-log
tcpdump icmp -i h2-eth0 > h2-240-log
### s1
tcpdump icmp -i s1-eth1 -w s1-permanent-log
tcpdump icmp -i s1-eth1 > s1-240-log

## de binário pra txt
tcpdump icmp -qns 0 -r s1-log > log.txt
## h3ping
hping3 --flood --rand-source 10.0.0.2 --icmp& sleep 300; killall -9 hping3

## Contar linhas
awk 'END {print NR,"lines"}' log.txt

## Filtro do Wireshark para coletar apenas pacotes do OpenFlow sem echo request/reply

of and not (of10.echo_request.type or of10.echo_reply.type)

# Links:
http://homepage.smc.edu/morgan_david/cs70/assignments/mac-spoofing.htm

https://ismellpackets.com/category/hping/

http://mininet.org/walkthrough/#other-switch-types

http://www.thegeekstuff.com/2011/03/sar-examples/?utm_source=feedburner

http://netcat.sourceforge.net/

https://www.digitalocean.com/community/tutorials/how-to-use-netcat-to-establish-and-test-tcp-and-udp-connections-on-a-vps

http://www.thegeekstuff.com/2012/04/nc-command-examples/?utm_source=feedburner

http://www.techniqal.com/blog/2005/06/20/simple-python-socket-test/

http://www.thegeekstuff.com/2011/03/sar-examples/?utm_source=feedburner

http://mininet.org/api/annotated.html

http://nullege.com/codes/search/mininet.topo.Topo.addLink

https://haryachyy.wordpress.com/2014/07/02/learning-pox-network-virtualization/

http://www.brianlinkletter.com/how-to-use-miniedit-mininets-graphical-user-interface/

### Artigo interessante:
http://www.ijritcc.org/download/browse/Volume_5_Issues/May_17_Volume_5_Issue_5/1494656188_13-05-2017.pdf

### Problema ao inicializar os switches:
https://github.com/mininet/mininet/issues/726