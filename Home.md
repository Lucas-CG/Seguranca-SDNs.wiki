# Comandos:
## Criar topologia
sudo mn --custom service_denial_topology.py --topo service-denial-topology --mac --controller remote
## Executar controlador
./pox.py log.level --DEBUG misc.of_tutorial
## Mostra os fluxos
ovs-ofctl dump-flows s1


# Links:
http://homepage.smc.edu/morgan_david/cs70/assignments/mac-spoofing.htm
https://ismellpackets.com/category/hping/
http://mininet.org/walkthrough/#other-switch-types
http://www.thegeekstuff.com/2011/03/sar-examples/?utm_source=feedburner