# enterprise-design

<b>Enterprise Multi-VLAN Network with Firewall, NAT</b>
<br>
<br>
<br>
<br>
<br>
<p><img width="787" height="734" alt="Screenshot 2026-02-20 173031" src="https://github.com/user-attachments/assets/f36c84cc-9166-483d-bfcd-b17e575eec6a" />
<br>Logical view of my network</P>
<br>
<br>
<br>
<br>
<br>
<p></P><img width="672" height="271" alt="Screenshot 2026-02-20 164414" src="https://github.com/user-attachments/assets/dab57c5e-46c2-4804-b3a3-3981ca48ca10" /><br>Setting security level on vlan interfaces, naming them and also supplying ip information so we can route through them properly and towards our public facing router and to the internet. We assigned these vlans to the ports being used by our internal and external traffic.</p>
<br>
<br>
<br>
<br>
<br>
<p></p><img width="579" height="170" alt="Screenshot 2026-02-20 164449" src="https://github.com/user-attachments/assets/571dece0-13a9-48ec-8ae1-022a420a508a" /><br>Creating two objects, giving them the correct subnet and creating the routes needed so NAT can work on our ip addresses.</p>
<br>
<br>
<br>
<br>
<br>
<p></p><br><img width="1855" height="165" alt="Screenshot 2026-02-20 165124" src="https://github.com/user-attachments/assets/d1e54a7a-48cb-440d-9ace-321d35ed76ef" /><br>Using the "show xlate" command on the cisco firewall and pinging from an end device on a vlan from the internal network. We can see the address translation happening in real time.</p>
<br>
<br>
<br>
<br>
<br>
<p></p><img width="700" height="458" alt="Screenshot 2026-02-20 164651" src="https://github.com/user-attachments/assets/642e7ac2-54aa-4bfa-ab08-680d3fe9d6c7" /><br>This image shows the config of our core router. We can see our sub-interfaces for each vlan, and the use of DHCP helper.</p>
<br>
<br>
<br>
<br>
<br>
<p></p><img width="520" height="124" alt="Screenshot 2026-02-20 164704" src="https://github.com/user-attachments/assets/34e5cc26-94be-4296-a679-9dbab1e9a80a" /><br>We enable OSPF and broadcast our networks to our adjoining router below. This is so the routers can broadcast their networks to each other.</p>
<br>
<br>
<br>
<br>
<br>
<p></p><img width="852" height="331" alt="Screenshot 2026-02-20 164754" src="https://github.com/user-attachments/assets/d8eaa0e8-a85d-4d51-b147-5db547fcbe48" /><br>We see here that our core router knows the neighboring routers' vlans through OSPF, marked with an "O" beside their address.</p>
<br>
<br>
<br>
<br>
<br>
<p></p><img width="674" height="62" alt="Screenshot 2026-02-20 164835" src="https://github.com/user-attachments/assets/bba6beb1-86f1-457d-8ce1-305579c2edce" /><br>Vlans that are assigned on our switch connected to our core router. We see 10, 20, 30 and the interface that they're connected to.</p>
<br>
<br>
<br>
<br>
<br>
<p></p><img width="809" height="710" alt="Screenshot 2026-02-20 164851" src="https://github.com/user-attachments/assets/aac6a8ff-4c62-4e2d-a878-0b357a99f63f" /><br>This is our DHCP server assigned on Vlan 10. The server has pools of addresses so it can properly assign each vlan within the range we have specified. We use the "ip helper-address" command so the interfaces know where to grab their ip from when we turn DHCP on from the end device itself.</p>

