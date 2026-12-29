# CTF-Documentation
# CTF Name : tryhackme
# Category : web exploitation
# Challenge Name : Pickle Rick

# Reconnaissance
# basic info
we have this web site over her rick and morty themes
<img width="1599" height="781" alt="over veiw" src="https://github.com/user-attachments/assets/6a31d292-39c2-44a5-a123-d0ead8480648" />


let's take look at source code for page and we get username 
<img width="1599" height="779" alt="getusename" src="https://github.com/user-attachments/assets/d0438f51-2d1b-4448-84a1-dd49947da2ca" />
# namp scan
<img width="1599" height="830" alt="port scan" src="https://github.com/user-attachments/assets/307b3157-cd2a-4632-a754-a2033e953a25" />
when we do port scan by nmap tool we get 22 SSH and 80 HTTP port open

# fuff 
and will use fuff for FUZZ endpoint  
<img width="1599" height="834" alt="endpoint" src="https://github.com/user-attachments/assets/36e09898-3537-4790-a8f3-1dc4aeca0b0c" />
we have robots.txt and portal.php or login.php this is important endpoints 

# following endpoint
<img width="1599" height="822" alt="rtxt" src="https://github.com/user-attachments/assets/1c163339-8663-4e58-8310-ed7f23bb51e1" />
and when we go to robots.txt we get password 


<img width="1599" height="816" alt="login" src="https://github.com/user-attachments/assets/d9355361-456e-4bec-8770-23d1e882d477" />
and login.php we get login page and we have password and username
<img width="1600" height="823" alt="encode" src="https://github.com/user-attachments/assets/5c0e9d65-2504-4922-b299-652ab64240bb" />
and when we take look at source page we get encode by base64 and when we decode we get rabbit hole so we get troll 


# linux command 
<img width="1596" height="730" alt="ls" src="https://github.com/user-attachments/assets/f2c0f8e2-0777-4cef-a1ae-b595b5061369" />

afte we login will see input text and when we do ls command will answer back with files ,so that means is linux command

<img width="1599" height="730" alt="no cat" src="https://github.com/user-attachments/assets/24dbbdc6-19cc-49e3-b354-b1a1d7f7328a" />
when we try to read file by cat command we get this 

command disabled and that means one something filter is block us 

<img width="1599" height="728" alt="1solve" src="https://github.com/user-attachments/assets/a248c744-f5fc-4a2a-ae12-c28a092d69d6" />
so to ignore filter will do ca\t 
we get first ingredient to help rick 

<img width="1599" height="728" alt="ls" src="https://github.com/user-attachments/assets/c7d629f2-5dec-4bfb-a20a-2272ec136d59" />
ls / to show us all directory and we need to access home/ and root/
let go to home first 
<img width="1599" height="740" alt="ls home" src="https://github.com/user-attachments/assets/9a702c1d-4937-4a23-82e9-a837ce2e613f" />
we get rick file 
<img width="1599" height="732" alt="ls home rick" src="https://github.com/user-attachments/assets/5ce94adc-46e9-4a0e-9acd-ff27c58d2c1b" />
and inside rick secnd ingredient 
<img width="1599" height="732" alt="2solve" src="https://github.com/user-attachments/assets/95226538-b348-4588-b77e-0f38f0a48b08" />
we get secnd ingredient

<img width="1599" height="730" alt="root" src="https://github.com/user-attachments/assets/69227eeb-1103-4c0b-a2a8-8386c24f5eb6" />
and inside root we 3rd file 
<img width="1599" height="773" alt="3solve" src="https://github.com/user-attachments/assets/302d4968-81ba-4029-b279-52cc894b9dfa" />
and we get 3 ingredient all of them 

Done!










