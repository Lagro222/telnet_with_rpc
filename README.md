# Telnet avec RPC 
## work flow
### client 
connecter au server avec un addresse par example (./telnet2_client localhost). \
donner la command pour le server avec le function  peut fain un boucle terminer si le client donner "exit" <img width="729" height="534" alt="peof_telnet" src="https://github.com/user-attachments/assets/2c50db3a-6be5-488f-a15e-700f52645937" /> \
on a deux argument cle (menu_1_arg) et (command) en stocker le command de client dans (command) et (menu_1_arg) envoyer ca dans le server
### server
activation: (./telnet2_server) \
on utilisant des static buffer pour stocker les commmand et les changement (changement de folder avec cd par example) et on ignore les premier space par example ("   ls -l")  \
<img width="734" height="287" alt="server_side" src="https://github.com/user-attachments/assets/040e52bb-1c25-4b7c-b747-7c465c34a6d2" /> \
pour le command "cd" en changer le chemain et en stocker le nevaux chemin dans le buffer responsable  "buffer[4096]" (en utilisant les command dans le nevaux chemin) si pas de changement dans le chemain en utilisant les commands dans chemain current
si le client donner le command "cd" sans arguments  en changer le chemain vers le HOME de machine . enfin just envoyer le resulat au client\
<img width="691" height="454" alt="path" src="https://github.com/user-attachments/assets/7c9ee35d-a355-420f-9a85-a1d4ebe43303" />\
en utilisont "popen()  avec fread()" pour recevoir les resultat de chaque command .enfin dans le dernier char de "buffer" en donne un '\0'
<img width="882" height="487" alt="popen" src="https://github.com/user-attachments/assets/261a995f-1a79-42db-91f7-8e7b05faf7ae" />



