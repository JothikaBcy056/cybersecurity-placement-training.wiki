JOHN THE RIPPER PASSWORD CRACKING:

Step 1: Go to linux create a file and save it in Downloads with any filename.
![Screenshot 2024-07-27 125321](https://github.com/user-attachments/assets/ffb616d2-5d1f-4919-8fd2-b24e1c2e0f71)
![Screenshot 2024-07-27 125356](https://github.com/user-attachments/assets/c59cfc9c-60f0-4555-be54-1132b780aad0)

Step 2: Right click on the file and touch the create archive option.
![Screenshot 2024-07-27 125449](https://github.com/user-attachments/assets/132f935f-3536-49cb-ac72-91727dd548b0)

Step 3: Click zip option and enter the password.
![Screenshot 2024-07-27 125525](https://github.com/user-attachments/assets/209caa6a-af7e-48d2-b700-01075ffd2d5c)

Step 4: Go to terminal and type sudo su enter the password for kali.
![Screenshot 2024-07-27 125609](https://github.com/user-attachments/assets/31aa58f2-d3fd-4052-a0c5-b637857defe2)

Step 5: Type man john it shows a detailed paragraph click q for quit.
![Screenshot 2024-07-27 143505](https://github.com/user-attachments/assets/cb7278ca-36ea-45a8-9291-4de38f2e9ba6)

Step 6: Type cd Downloads command to go inside the Downloads.

Step 7: Type ls to list the Downloads.

Step 8: Type zip2john fkower.zip>hash.txt and use ls command.
![Screenshot 2024-07-27 144257](https://github.com/user-attachments/assets/864ba406-e4f2-4a25-bd67-e4b4d1ddba06)

Step 9: Type cat hash.txt and ls to list.
![Screenshot 2024-07-27 144342](https://github.com/user-attachments/assets/6854c333-0cd8-47e3-9b12-b62b301ccf91)

Step 10: Use john --format=zip hash.txt and the password has been cracked and the result has been displayed.
![Screenshot 2024-07-27 144445](https://github.com/user-attachments/assets/89d864e2-5e6b-434e-ba97-c7c7ccc11bf4)

