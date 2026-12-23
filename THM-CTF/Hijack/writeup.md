# <div align="center">[Hijack CTF](https://tryhackme.com/room/hijack)</div>
<div align="center">Misconfigs conquered, identities claimed.
</div>

<div align="center">
  <img width="265" height="256" alt="image" src="https://github.com/user-attachments/assets/4802dad8-6ecf-4cdb-98fa-1aaead8bddc7" />
</div>

## 1. What is the user flag?
Started performing `nmap` to check for open ports :
<p align="center">
  <img width="940" height="883" alt="image" src="https://github.com/user-attachments/assets/c81eb136-83b8-4f33-8904-60c9c3c71f22" />
</p>

Learned about how to abuse `NFS` i.e mount and look what share we can access :
<p align="center">
  <img width="817" height="762" alt="image" src="https://github.com/user-attachments/assets/01622d07-11ce-4bdd-a175-c39809cd72bb" />
</p>

Found credentials for `FTP` in text file :
<p align="center">
  <img width="651" height="141" alt="image" src="https://github.com/user-attachments/assets/63ad734a-3add-4bad-bc2d-9f99ff6fd9a0" />
</p>

Login into `FTP` using the credentials we found and got 2 more text files on `FTP` :
<p align="center">
  <img width="940" height="505" alt="image" src="https://github.com/user-attachments/assets/4fa6bcd0-f48b-4e5d-9d2a-8dc03f9be49a" />
</p>

We have password list from admin and text message :
<p align="center">
  <img width="940" height="171" alt="image" src="https://github.com/user-attachments/assets/acd34ec2-ec78-4e1b-a840-0c43639691a6" />
</p>

Further we have to tried many authenication attacks on the sign up page like enumerating user , rate limiting and tried to sign up as user and found that user cookies are base64 encoded after decoding it we found it is stored like this username:hashedpassword we can use python to automate it and get admin session Code is attached in this repo :
<p align="center">
  <img width="940" height="394" alt="image" src="https://github.com/user-attachments/assets/76751831-df37-42c6-a9b7-29f4237866e1" />
</p>

Found the cookie and password use them in current section and gain admin access :
<p align="center">
  <img width="865" height="97" alt="image" src="https://github.com/user-attachments/assets/0ce775c7-1977-49f0-8197-71f215788a36" />
</p>

<p align="center">
  <img width="1036" height="43" alt="image" src="https://github.com/user-attachments/assets/59774470-840c-435a-8438-90544e93f49e" />
</p>

Got access as admin and now we can use reverse shell command and get CLI access :
<p align="center">
  <img width="940" height="363" alt="image" src="https://github.com/user-attachments/assets/0accd05e-f098-4c07-9195-4e3ec815f118" />
</p>

We searched a bit and found out credentials in `config.php` file : 
<p align="center">
  <img width="877" height="757" alt="image" src="https://github.com/user-attachments/assets/f67ac92f-1c5d-43e9-8090-ed5dc4871455" />
</p>

Using the above credentials changed from `www-data` to `rick` and got user flag :
<p align="center">
  <img width="828" height="460" alt="image" src="https://github.com/user-attachments/assets/e48a9673-a59b-4ea8-96c8-384b05c4d954" />
</p>

## 2.What is the root flag?
Finding rick can run `apache2` as `root`, without password, with environment variables honored (notably LD_LIBRARY_PATH) : 
<p align="center">
  <img width="940" height="205" alt="image" src="https://github.com/user-attachments/assets/a315e87b-f78d-4f9e-9362-e4f1c4103684" />
</p>

Learned about how shared library hijacking can be performed,We’ll provide a malicious libcrypt.so.1 that spawns a root shell when Apache loads it :
<p align="center">
  <img width="659" height="714" alt="image" src="https://github.com/user-attachments/assets/1edf118b-4b62-4815-ba72-f156b4046fcd" />
</p>

Compile as a shared object with the exact library name Apache expects:
```
gcc -shared -fPIC hijack.c -o /tmp/libcrypt.so.1
```
<p align="center">
  <img width="715" height="65" alt="image" src="https://github.com/user-attachments/assets/f1149f7e-00d1-4482-99cd-ba5ae062d22f" />
</p>

Run `apache2` via sudo with our library path injected i.e in `/tmp` and got the root flag :
```
sudo LD_LIBRARY_PATH=/tmp /usr/sbin/apache2 -f /etc/apache2/apache2.conf -d /etc/apache2
```
<p align="center">
  <img width="895" height="361" alt="image" src="https://github.com/user-attachments/assets/0b029a9a-c1e7-4dee-afff-eb29b328ddcf" />
</p>

Room Completed !






