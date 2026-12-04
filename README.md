# PASSWORD-CRACKING-WITH-JOHNTHERIPPER-WK3-PM1-NETWORKWALKS
john the Ripper (JTR) is a popular password cracking tool used by security professionals to test how strong passwords are. It started as a tool for Unix systems but now works on Windows, Linux, and Mac. It can check many types of password hashes and also unlock password protected files like PDF, ZIP, and Office documents.
Crack the password of attached PDF file (My Locked PDF1.pdf) using JTR JOHN and JTR JOHNNY tools on your Windows PC.
Crack the password of attached PDF file (My Locked PDF1.pdf) using JTR JOHN and JTR JOHNNY tools on your Windows PC.
<img width="1303" height="590" alt="image" src="https://github.com/user-attachments/assets/deef2f7e-1b6e-4170-bfc3-5af03990ef37" />
STEP 2 Download Johnny GUI from official website: https://openwall.info/wiki/john/johnny

<img width="1680" height="345" alt="image" src="https://github.com/user-attachments/assets/33004ed0-fb6a-47dd-825c-891cfad7bdae" />
Run the setup file & install Johnny as shown in below
<img width="1089" height="177" alt="image" src="https://github.com/user-attachments/assets/52080482-85af-4797-b6a1-3ac1d24dc82c" />

After installation, open Johnny:
<img width="274" height="387" alt="image" src="https://github.com/user-attachments/assets/f31ce9dc-1d72-430f-ad97-56947db30860" />

Click on settings & browse
<img width="977" height="731" alt="image" src="https://github.com/user-attachments/assets/b63cd56d-760d-4b98-bcba-e19ff5e9cd19" />

Select John.exe:
<img width="923" height="554" alt="image" src="https://github.com/user-attachments/assets/416b32f7-2e3e-4236-9a59-f4c325ebe5dd" />

john.exe file is located in the run folder as shown in this screenshot.

<img width="988" height="733" alt="image" src="https://github.com/user-attachments/assets/f3fa48fa-34d7-4259-a2a6-c92596ac572f" />

STEP 3 Follow below steps to crack the password. Download the encrypted PDF file to your PC:

Open the hash website & upload your pdf file to find its hash: https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php

<img width="1410" height="648" alt="image" src="https://github.com/user-attachments/assets/d8213e76-a0d8-4cdf-837a-febd683b52f5" />

Browse the PDF file & click on Upload:
<img width="1214" height="813" alt="image" src="https://github.com/user-attachments/assets/add0fa3c-75ac-410c-a8b9-7ff38c20acbf" />

Note: If your hash contains extra characters like b' in the start then make sure to remove those when saving in txt file (hash value should be in the format shown in above screenshot i.e
Open and Paste the hash value inside notepad: Save as Text Document Save the file with name hash1.txt:
<img width="897" height="243" alt="image" src="https://github.com/user-attachments/assets/96646f08-b11f-44f1-8640-67007b2b3fcd" />

Open Johnny again:
<img width="962" height="711" alt="image" src="https://github.com/user-attachments/assets/83a5a566-67d3-49de-b1f6-88b6a7c7412c" />

Click on ‘Open password file’:
<img width="558" height="300" alt="image" src="https://github.com/user-attachments/assets/0e40ab2f-c3be-48f8-8dea-d1832abe9f74" />

Browse to the hash1.txt file that you have just saved & click on Open:

<img width="623" height="271" alt="image" src="https://github.com/user-attachments/assets/46d0628e-f198-437e-9fbb-3a8701d9e7c6" />

Click on ‘Start new attack’:
<img width="967" height="703" alt="image" src="https://github.com/user-attachments/assets/6e7bee33-b0ac-49f5-9374-4749231f3f96" />

Your PDF file password will be cracked (it might take some time depending on your computer speed & password complexity):

<img width="967" height="703" alt="image" src="https://github.com/user-attachments/assets/2af6dbc6-66dd-4a86-a869-a699323929d0" />

Now you can use this password to open your PDF file.
Open the encrypted PDF:
<img width="982" height="299" alt="image" src="https://github.com/user-attachments/assets/60699d0a-27bf-4b13-aeaf-506adc36cc9b" />

Enter the password (which you have just cracked):
<img width="1346" height="586" alt="image" src="https://github.com/user-attachments/assets/d025e726-7e73-4d0d-ab9e-294dc8d4975d" />

Your PDF file will open.
<img width="810" height="551" alt="image" src="https://github.com/user-attachments/assets/9c2632fd-cab3-41a4-ae52-2d2a7dd05ad7" />
Encryption is a two-way function; what is encrypted can be decrypted with the proper key. Hashing, however, is a one-way function that scrambles plain text to produce a unique message digest
end
