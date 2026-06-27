**Agent Sudo Room by Akul Upadhyay**

1.  Starting Nmap Enumeration on Target IP

Using flags -A (for combining -sC -sV -O ) and t5 for faster output

1.  Open ports by nmap  
      
    21,22,80 are open  
    <br/>
2.  Visited website since port 80 is open  
    
3.  Using a plugin to change my user-agent  
    
4.  Change user agent to alphabets as given in the hint comment of the source page now after trial and error agent ‘C’ worked.  
    

1.  Answers to section 1 are:

1.  Attempting to brute force the FTP password:

1.  Log into FTP as chris

1.  Mget all the files

0

1.  Show the contents of the message

1.  Do binwalk over both the files

1.  To extract run as root and give the -e flag for extraction

1.  Using zip2john create a hash of the zip file for hashing and then use john hash.txt for the password of the zip file.

1.  Use 7zip tool using 7z x command to extract the zip file.

1.  Extract the txt file and read it to get the steg which after doing a base64 decode on cyberchef will give us Area51

1.  Using the same method extract info from the other image which contains username and password for james and SSH into it.

1.  As I am james I check sudo -l and sudo -V for finding the vulnerabilities and also I did ls to find the user flag. After searching for the sudo version number on exploit DB and I get the CVE number and then I also got the exploit to run.

1.  After getting the root privileges by escalating using sudo -u#-1 /bin/bash it gives us root privileges.

1.  The final answers were as follows: