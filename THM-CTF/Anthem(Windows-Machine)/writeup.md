# <div align="center">[Anthem](https://tryhackme.com/room/anthem)</div>
<div align="center">Exploit a Windows machine in this beginner level challenge.
</div>

<div align="center">
  <img width="250" height="250" alt="image" src="https://github.com/user-attachments/assets/09192730-b17b-4f13-a7d4-5c1797839523" />
</div>

## 1.Spot the Flags?
Started by performing `nmap` on the target machine :
<p align="center">
  <img width="940" height="655" alt="image" src="https://github.com/user-attachments/assets/6c1d7f9e-063f-4881-90ab-62524fce6723" />
</p>

First things to check on a website is `robots.txt` or `sitemap.xml` :
<p align="center">
  <img width="892" height="342" alt="image" src="https://github.com/user-attachments/assets/c69b5690-1cc4-4c92-a7d7-bf05b65d3e28" />
</p>

Visiting the website and looking at the source code found a flag :
<p align="center">
  <img width="888" height="318" alt="image" src="https://github.com/user-attachments/assets/4844a1cf-0f0f-443b-88e9-2747e11172b7" />
</p>

Found another flag for different web directory path :
<p align="center">
  <img width="880" height="655" alt="image" src="https://github.com/user-attachments/assets/6fbe96c5-5359-4ee4-bbfc-5f7fd699a7ca" />
</p>

Found another flag for different web directory path :
<p align="center">
  <img width="877" height="567" alt="image" src="https://github.com/user-attachments/assets/78c59479-4434-4650-9565-3a4f5473baac" />
</p>

Found the last flag for spot the flag ones :
<p align="center">
  <img width="888" height="273" alt="image" src="https://github.com/user-attachments/assets/11b4d769-d0df-441b-b8d5-22f4d9aa0a6d" />
</p>

## 2.Gain initial access to the machine, what is the contents of user.txt?
We tried default usernames and passwords but it did not worked , Then remembered the poem and used initials of `Solomon Grundy` and password from the `robots.txt` file :
<p align="center">
  <img width="940" height="662" alt="image" src="https://github.com/user-attachments/assets/c0ca5dd6-f821-4fcc-bf58-cbb8ce070b0a" />
</p>

We know that `3389` port is open so we can use `rdesktop` or `xfreerdp` and try the same username and password and got user flag :
<p align="center">
  <img width="872" height="627" alt="image" src="https://github.com/user-attachments/assets/2db833f2-184a-4c36-b386-70c83365a99e" />
</p>

## 3.Can we spot the admin password?
Then either using `winpeas` or using `icals` and `find` command we found this hidden file :
```
for /f "delims=" %F in ('dir /a:h-d /s /b C:\') do @icacls "%F" /c 2>nul | find /i "NT AUTHORITY\SYSTEM" >nul && echo %F
```
OR 
Use manual approach mentioned below :
```
•	Open File Explorer.
•	Go to This PC → Local Disk C.
•	Click View → Enable Hidden Files.
•	Open Backup Folder.
•	Click Restore.
•	A popup appears.
•	Right-click → Properties → Security → Edit.
•	Add User: SG
•	We get the admin password!
```

<p align="center">
  <img width="940" height="673" alt="image" src="https://github.com/user-attachments/assets/5cd3fbec-f641-47e8-b4c1-8957f5fa37e0" />
</p>

Now open the `restore` file again we should be able to see password :
<p align="center">
  <img width="876" height="592" alt="image" src="https://github.com/user-attachments/assets/a78048ff-3280-4cf0-ab91-f92b1b17bdda" />
</p>

Now we can login as `Administrator` user with the password :
<p align="center">
  <img width="886" height="628" alt="image" src="https://github.com/user-attachments/assets/33849b98-c227-40d0-9ddc-9f9c43a35675" />
</p>

Finally we found the root flag :
<p align="center">
  <img width="820" height="341" alt="image" src="https://github.com/user-attachments/assets/82eb4102-3bc4-42df-8251-6af66a0a52a8" />
</p>

Room Completed !




