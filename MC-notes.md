pertaining to RENCI vm lab at consortium

Passwordless SSH

Generate ssh private and public keys

$ sudo apt-get install openssh-server

$ ssh-keygen -t rsa 

$ cp ~/.ssh/id_rsa* roles/common/files/


Generate Required iRODS keys

modify group_vars/all file

Generate zone key and modify the value of zone_key

$ (openssl rand -base64 16 | sed 's,/,S,g' | sed 's,+,_,g' | cut -c 1-16 | tr -d '\n' ; echo "")

Generate negotiation key and modify the value of negotiation_key

$ openssl rand -base64 32 | sed 's,/,S,g' | sed 's,+,_,g' | cut -c 1-32

Generate control plane key and modify the value of controle plane key

$ openssl rand -base64 32 | sed 's,/,S,g' | sed 's,+,_,g' | cut -c 1-32


**MC**

mconway@mikesubuntu:~/temp/key$ ssh-keygen -t rsa

Generating public/private rsa key pair.

Enter file in which to save the key (/home/mconway/.ssh/id_rsa): 

Enter passphrase (empty for no passphrase): 

Enter same passphrase again: 

Your identification has been saved in /home/mconway/.ssh/id_rsa.

Your public key has been saved in /home/mconway/.ssh/id_rsa.pub.






