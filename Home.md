DAY 1
Wireshark :

    Open the Wireshark using Terminal or Application:


![wireshack0](https://github.com/user-attachments/assets/6e94b4cd-f665-4458-960d-0f9ad14c1bbc)


For GUI version please follow the steps:

    Open Application from the left top corner

    Pentesting > Sniffing & Spoofing > Wireshark.

    Open the vulnerable website for example : testfire.net

![wireshack1](https://github.com/user-attachments/assets/883d1872-9db9-444f-8091-afffaacef768)


    Now start capture the packets using wireshark by clicking on the interface:

![348770286-aa21702f-68de-48cb-a942-6f9d9b417ae5](https://github.com/user-attachments/assets/24ff1c09-1edd-478a-8460-cee98fc95d05)


![wireshack2](https://github.com/user-attachments/assets/59f6cb6b-6996-40de-9402-4b23341f8a9e)


    Now enter the id and password in the login page:

![wireshack1](https://github.com/user-attachments/assets/4de6a4a5-5dfa-4566-b13a-5c44a1e2d8fd)


    After entering the password and look at the captured packets by wireshark:
        Now enter the code on the search bar to get the "POST" packets

            http.request.method=="POST"

![WIRESHACK3](https://github.com/user-attachments/assets/46622edd-2556-475f-9571-3bbea80c58b7)

    Look at the http protocol line and select it:
        By the right bottom corner we might see a big box with many details in it
        Scroll down and get the uid & passwd names.

![WIRESHACK4](https://github.com/user-attachments/assets/5c755335-1796-40a3-bc7a-c6d8c7c3e75e)


Thats it, We learned how to capture a packet on http website using Wireshark.