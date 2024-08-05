## PASSWORD CRACK WITH CRUNCH

- to install crunch software in linux open terminal and enter the following code as root user
(sudo apt install crunch)

![1 (1)](https://github.com/user-attachments/assets/33583926-a862-4c49-a74f-2e5d141e20e0)

- to use the crunch application enter (crunch -h) in terminal

![2](https://github.com/user-attachments/assets/57c9c8c2-0a32-476d-8fbc-bf72d7c404e1)

- Now enter a file and type the code to create a payload of your own (crunch 7 7 1234567890 -t dead@@@ -o worldlist-output.txt) this is for numerical value

-  now use (ls) to check output file is create or not if file created successfully use cat function to open it (cat worldlist-output.txt)

![4](https://github.com/user-attachments/assets/984bd116-2a31-4f03-8727-899670569014)

- now for alphabet value we will use this code (crunch 3 4 abc / crunch 6 7 abcdef)

![5](https://github.com/user-attachments/assets/c8fb181a-af7e-47c6-a181-fc8a5a039fa9)

![6](https://github.com/user-attachments/assets/d475cfc5-effb-41ee-af23-7787f79565e4)


## Password cracking using john tool:

First create a Zip file and set a password :

![Screenshot 2024-07-27 124146](https://github.com/user-attachments/assets/9dc5ad05-c89d-4fcf-a284-b4d45e92df61)

Drag and drop into Linux in Desktop:

![Screenshot 2024-07-27 123921](https://github.com/user-attachments/assets/2018ea31-fcd7-483e-b2e4-e6232b521d3d)

Using the command "Zip2john filename.zip>zip _hash.txt" to covert zip file into Hash file: 

![Screenshot 2024-07-27 123907](https://github.com/user-attachments/assets/7bb6f5d0-1f7f-4df2-baa2-2a43f1bdd422)


To crack the password using john command "john -show zip_hash.txt" Another command john --format=zip zip_hash.txt:

![Screenshot 2024-07-27 123511](https://github.com/user-attachments/assets/1747727d-fed3-40a8-91da-b82c543f0f75)
