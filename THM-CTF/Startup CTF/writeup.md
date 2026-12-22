# <div align="center">[Startup CTF](https://tryhackme.com/room/startup)</div>
<div align="center">Abuse traditional vulnerabilities via untraditional means.
</div>

<div align="center">
  <img width="250" height="250" alt="image" src="https://github.com/user-attachments/assets/0a678b2a-5509-4f89-acf9-2cfdb8eb0dc2" />
</div>

## 1. What are the contents of user.txt?
Start the machine and visited the site :
<p align="center">
  <img width="940" height="519" alt="image" src="https://github.com/user-attachments/assets/ad5b791e-acca-49cf-b157-6a25db7b49d1" />
</p>

Then enumerate the machine using `nmap` for open ports :
<p align="center">
  <img width="940" height="612" alt="image" src="https://github.com/user-attachments/assets/cb498782-632a-4b85-937f-1b7c0eb646c8" />
</p>

Using `gobuster` for directory enumeration and found a directory :
<p align="center">
  <img width="940" height="538" alt="image" src="https://github.com/user-attachments/assets/09fc2ca1-4de8-48eb-b46c-5f06ac8b7576" />
</p>

Visiting the `\files` directory and we will try to upload files using `ftp` :
<p align="center">
  <img width="919" height="597" alt="image" src="https://github.com/user-attachments/assets/538c0330-d137-4703-b8b3-b7b982cac8e4" />
</p>

Get the Web shell from [here](https://github.com/artyuum/simple-php-web-shell/blob/master/index.php) :
<p align="center">
  <img width="940" height="743" alt="image" src="https://github.com/user-attachments/assets/1862f884-abad-4be6-8122-a3ae5e4f965e" />
</p>

Uploading the command Web shell so we can execute commands using `ftp` :
<p align="center">
  <img width="940" height="490" alt="image" src="https://github.com/user-attachments/assets/6b941100-4952-4450-bc31-dff1b4a9f940" />
</p>

Now we can get reverse shell :
<p align="center">
  <img width="940" height="316" alt="image" src="https://github.com/user-attachments/assets/21d5a1b5-baa0-4010-ba47-9be6690de745" />
</p>

Start a `netcat` listener on our kali machine and got access :
<p align="center">
  <img width="940" height="614" alt="image" src="https://github.com/user-attachments/assets/0d6ba944-3479-4ae3-bbe8-08c6283d1f72" />
</p>
  
Found a `pcap` file we need to analyze it so we started python server and transfer the file to our local kali mahine :
<p align="center">
  <img width="872" height="167" alt="image" src="https://github.com/user-attachments/assets/add44054-65d6-4d08-98f3-6a3750b08c4b" />
</p>

<p align="center">
  <img width="940" height="250" alt="image" src="https://github.com/user-attachments/assets/f840e9a8-e446-4495-aad3-03984fc0d3bd" />
</p>

<p align="center">
  <img width="940" height="229" alt="image" src="https://github.com/user-attachments/assets/e8121603-2a62-4fa1-a4c8-cac5a74fce44" />
</p>

Took some time and found that we have to follow stream of a packet :
<p align="center">
  <img width="940" height="401" alt="image" src="https://github.com/user-attachments/assets/9378a6aa-b569-4fa0-b06f-379c2c659910" />
</p>

Found the password :
<p align="center">
  <img width="891" height="785" alt="image" src="https://github.com/user-attachments/assets/3a68a81a-b5e0-402f-82f5-a1fd76f5be1f" />
</p>

Using ssh we logged in and got our user flag:
<p align="center">
  <img width="1050" height="747" alt="image" src="https://github.com/user-attachments/assets/c8f61784-63af-46b9-847e-02471af38ff4" />
</p>

## 2. What are the contents of root.txt?
We did `sudo -l` but we cannot then did `ls -la` and found a script that can run as `root` :
<p align="center">
  <img width="940" height="735" alt="image" src="https://github.com/user-attachments/assets/0d882bd7-5b72-4410-9e72-694880b16701" />
</p>

We did changes in that script and wrote reverse shell script :
<p align="center">
  <img width="923" height="263" alt="image" src="https://github.com/user-attachments/assets/744e7011-7027-4905-bd7e-186cf699ae9a" />
</p>

Startup listener on our local machine and got access as `root` :
<p align="center">
  <img width="993" height="532" alt="image" src="https://github.com/user-attachments/assets/cb637ad4-f433-415d-a9e1-4838d64c73f9" />
</p>

Room Completed !





