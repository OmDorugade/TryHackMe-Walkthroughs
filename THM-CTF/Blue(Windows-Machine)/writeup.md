# <div align="center">[Blue](https://tryhackme.com/room/blue)</div>
<div align="center">Deploy & hack into a Windows machine, leveraging common misconfigurations issues.
</div>

<div align="center">
  <img width="250" height="250" alt="image" src="https://github.com/user-attachments/assets/0101c7e3-cb45-4820-a6d1-4e582b033bb8" />
</div>

## 1.Initial Recon and Access
Using `nmap` scan for open ports :
<p align="center">
  <img width="940" height="933" alt="image" src="https://github.com/user-attachments/assets/aa44980c-9f08-42e4-b8b9-82ed5b92a914" />
</p>

Using `nmap` script and vulnerability switch to find vulnerable service on 135,139,445 ports :
<p align="center">
  <img width="940" height="616" alt="image" src="https://github.com/user-attachments/assets/8277f945-a95c-4a22-a75a-b8d03f784de7" />
</p>

Using the THM guide we have to search for `ms17-010` smb vulnerability and abuse it , It appears it is the Eternal Blue vulnerability :
<p align="center">
  <img width="940" height="351" alt="image" src="https://github.com/user-attachments/assets/1ee17168-165f-4b1e-a749-4fd83f04d69f" />
</p>

Yes it is Eternal Blue Vulnerability , Using the metasploit module `exploit/windows/smb/ms17_010_eternalblue` exploit it :
<p align="center">
  <img width="940" height="521" alt="image" src="https://github.com/user-attachments/assets/035bc4b2-b6ae-4c93-9b9a-88079a9b96d5" />
</p>

Set the LHOSTS,RHOSTS,LPORT and run the module :
<p align="center">
  <img width="940" height="601" alt="image" src="https://github.com/user-attachments/assets/6facd114-6092-4907-a3f7-e1684ba2e1f7" />
</p>

Set the target and exploit it :
<p align="center">
  <img width="940" height="488" alt="image" src="https://github.com/user-attachments/assets/f7c06d98-891e-431d-a949-1468c9a05b10" />
</p>

We got the Shell of the target machine :
<p align="center">
  <img width="940" height="826" alt="image" src="https://github.com/user-attachments/assets/15700f57-4f93-48cc-aec0-ae1f7ec0627c" />
</p>

Converted the Windows Shell to meterpreter session so we can use linux commands using meterpreter session :
<p align="center">
  <img width="940" height="520" alt="image" src="https://github.com/user-attachments/assets/8403eee0-c451-4366-9a44-f8ab78ff18b4" />
</p>

Got the meterpreter shell and now we can execute linux commands on Windows machine :
<p align="center">
  <img width="940" height="747" alt="image" src="https://github.com/user-attachments/assets/a55c7aeb-f0c1-477d-b0a5-064bc0a4b6d0" />
</p>

Using `hashdump` command we dumped all hashes for accounts so we can crack it offline using `john` :
<p align="center">
  <img width="842" height="183" alt="image" src="https://github.com/user-attachments/assets/decfd866-76d9-4512-972d-f196466914b6" />
</p>

Cracked the password using `john` :
<p align="center">
  <img width="897" height="302" alt="image" src="https://github.com/user-attachments/assets/56e3585f-ae9f-4b65-a2bd-a5433893e50d" />
</p>

We can use `search`,`find` or `locate` to find where are the file in the windows and found the first and second flag :
<p align="center">
  <img width="887" height="738" alt="image" src="https://github.com/user-attachments/assets/6093d5ec-692f-4ee4-9d82-805388cacc0e" />
</p>

Got the second and third flag :
<p align="center">
  <img width="891" height="453" alt="image" src="https://github.com/user-attachments/assets/e0abab98-3d60-4518-94bd-f7c79d8b2689" />
</p>

<p align="center">
  <img width="965" height="127" alt="image" src="https://github.com/user-attachments/assets/a3d4dc62-8380-4c7f-9abc-39235b661d9f" />
</p>

Room Completed !




