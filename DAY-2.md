
## BURPSUITE

how i perform a burp suite:-

step 1 - open the terminal and enter the root user by use follow code (sudo su)

step 2 - now to use burp suite application enter follow code in the terminal (burp suite)
![1](https://github.com/user-attachments/assets/31e571e4-ef0d-4687-9bde-414343140263)

step 3 - open a webpage with login dashboard(webpage used is altoro mutual) to act like a victim and enter a random UID and password. now press login button
![4](https://github.com/user-attachments/assets/1151d733-c1e7-4007-b6bd-84ecdee428c9)

step 4 - now we will be change some network settings ,so enter browser settings , open network settings and change to manual proxy.
![2](https://github.com/user-attachments/assets/551a03f2-396f-455e-93d4-327f565a2839)

step 5 - we will enter our IP address and port manually, now click OK button
![3](https://github.com/user-attachments/assets/de35fe0b-7a68-43d1-8e20-5f79a63eee46)

step 6 - by starting the scanning face of webpage we will be able to UID and password. now by forward load request we insert payload
![5](https://github.com/user-attachments/assets/79d1a3be-4531-43e4-aed8-4606bd2f58af)

step 7 - to insert payload ,we have to send a request to intruder by clicking 3 line drop menu by clicking "send to intruder" button  
![7](https://github.com/user-attachments/assets/17edb78c-d4a0-4bb5-bc6b-8ef4c2dd38cd)

step 8 - to attach payload we have to download a payload (xss payload from https://github.com/payloadbox/xss-payload-list.git)

step 9 - after the complete the download of payload , in burpsuite application move to intruder tab ,load the payload with menu given 
![8](https://github.com/user-attachments/assets/24b8c5b6-84d4-461c-bf23-58baef230095)

step 10 - click on the start attack button in right  top conner.
![9](https://github.com/user-attachments/assets/3548483c-f5b9-4cfd-baac-2345ba9e0d2f)

the injection of payload will start
that all we learned today!

 