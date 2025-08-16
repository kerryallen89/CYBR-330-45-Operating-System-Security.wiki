# Week 7: Lab - Encryption

You will be using the Windows Server 2012 system on [Champlain's VCenter](https://champlain.instructure.com/courses/2472770/pages/virtual-labs-on-champlains-vcenter) for this lab. While the lab is structured as a quiz, it is not a quiz in the traditional sense. You can enter and exit as often as you need to during the course of the week. You can also use any resources necessary to perform the lab.

## Question 1

Create a new text document anywhere on the system. Write your name, and write a short (less than 30 bytes), snappy message of your choice into the file (There MUST be content in the file).

* What did you name the document?
* What is the “size” of the file?
* What is the “size on disk” of the file? 

<img width="748" height="343" alt="image" src="https://github.com/user-attachments/assets/dfef4ccd-7f08-4d68-ad20-93c1a42e5506" />

<img width="754" height="113" alt="image" src="https://github.com/user-attachments/assets/5d84bb64-5166-4752-908c-bea2854d2b55" />

<img width="786" height="324" alt="image" src="https://github.com/user-attachments/assets/a90dd085-d9dc-4da8-9580-615478cf6e08" />

<img width="376" height="338" alt="image" src="https://github.com/user-attachments/assets/08f12469-5f09-4d5a-9241-6dae77386179" />

<img width="366" height="502" alt="image" src="https://github.com/user-attachments/assets/f953d5b1-791d-4c29-b0fb-a3538fc23904" />

### **Actual Response**

I had named it **"The Cool Document"**

The size of the text document was **27 bytes** with the message "Kerry Allen Hello There!"

The size on the disk of the file is **0 bytes** according to the file's properties.

## Question 2

Access the properties on your new text document and select the General tab then click on the "Advanced" button near the bottom. Check the box that will encrypt the file. You will need to keep clicking OK until you leave the properties dialog box. Along the way, you will be asked whether you want to encrypt the directory or just the file. Select just the file. Check the properties again.

* What is the “size” of the file?
* What is the “size on disk” of the file?
* Does encryption seem to change either of those sizes?
* Copy this file to C:\EFS

<img width="340" height="164" alt="image" src="https://github.com/user-attachments/assets/47ad6fa0-1ae2-4ed6-aecb-2e4453d6564d" />

<img width="377" height="286" alt="image" src="https://github.com/user-attachments/assets/127a8d09-b089-480c-afe0-b5357de3228d" />

<img width="328" height="50" alt="image" src="https://github.com/user-attachments/assets/99fa6926-4f25-4ec0-a13b-78670f304a55" />

<img width="388" height="267" alt="image" src="https://github.com/user-attachments/assets/a24bf0d8-dd39-419f-896b-18076e0d8f4e" />

<img width="790" height="399" alt="image" src="https://github.com/user-attachments/assets/9d896e9b-d057-4640-8049-9fc152f82f6c" />

### **Actual Response**

The size of the file didn't change, as it stayed at **27 bytes**. The size on the disk of the file did change, though. It is now at **4.00 KB** or **4,096 bytes**. Encrypting the file doesn't increase the actual size of the file due to the contents being the same, but increases the size of the file on the disk due to needing extra stuff in order for it to be decrypted (keys now being needed for decryption, headers and extra data being used, etc.) So inherently, encrypting a file doesn't change the content of the file (the actual size of it) but adds more information to the disk in order for that file to be opened and decrypted properly.

## Question 3

Using the User Accounts module in the Control Panel, create a new user account. Log out as Administrator and log in as your new user. Create a text file, give the file a different name than the file you created in step one. Similar to step one, create a short (less than 30 bytes) text message in the file. Copy this file to C:\EFS

* What did you name the document?
* What is the “size” of the file?
* What is the “size on disk” of the file? 

<img width="749" height="188" alt="image" src="https://github.com/user-attachments/assets/9be668bf-4334-40eb-a81a-d3546e805388" />

<img width="355" height="44" alt="image" src="https://github.com/user-attachments/assets/b0cba63d-82ab-481c-a9b8-940137d10846" />

<img width="631" height="343" alt="image" src="https://github.com/user-attachments/assets/b491f94f-8c72-4c40-b762-f15c94641d3e" />

<img width="666" height="365" alt="image" src="https://github.com/user-attachments/assets/d7c26c6d-1405-488a-b2f7-f0e994ccf812" />

<img width="455" height="297" alt="image" src="https://github.com/user-attachments/assets/f1743b38-db50-410c-b83b-03bb93151fcf" />

<img width="440" height="142" alt="image" src="https://github.com/user-attachments/assets/52afc20a-a4d4-4ff9-b968-cbf5f9c34f53" />

<img width="539" height="285" alt="image" src="https://github.com/user-attachments/assets/984aba4d-8eb9-405f-9d3d-7145cf7ac76f" />

<img width="716" height="118" alt="image" src="https://github.com/user-attachments/assets/17894051-a6ae-4c48-a8ff-eb8ad788d740" />

<img width="362" height="498" alt="image" src="https://github.com/user-attachments/assets/a9a2162b-eae9-46be-91bc-052a58f89197" />

<img width="793" height="185" alt="image" src="https://github.com/user-attachments/assets/70667e0c-37ee-4942-ba7b-9530ffb1661f" />

### **Actual Response**

In my new account, kerry.allen-hi, I made the document called **The Other Document**.

Inside the document, I put the message as "this isn't as cool", and it has the size of **18 bytes**.

The size on disk of the file is **0 bytes**.

## Question 4

Encrypt the file you just created as the new user, following all the same steps that you used for this in question 2.

* What is the “size” of the file?
* What is the “size on disk” of the file?
* Does encryption seem to change either of those sizes?

<img width="794" height="169" alt="image" src="https://github.com/user-attachments/assets/ffc06532-ecdf-4b68-8a41-8a8ffa50e481" />

<img width="368" height="503" alt="image" src="https://github.com/user-attachments/assets/4e80ef8f-ded3-47ee-94c2-551b66c9f05d" />

### **Actual Response**

The size of the file is still 18 **bytes**

The size of the file on the disk is now **4.00 KB** or **4,096 bytes**.

Once again, as I stated before, the encryption doesn't change the actual size of the file because the syntax within it isn't changing. The reason why the size of the disk is changing is because the keys and extra data needed to encrypt and open that file are being added onto the disk, not inside the actual document.

## Question 5

While still logged on as the new user, check permissions on each file in the C:\EFS folder (from file explorer, right-click, select “properties”, then select the security tab). 

What permissions are on each file?

<img width="503" height="486" alt="image" src="https://github.com/user-attachments/assets/0c7b8aa8-2bcf-46f0-9380-c14ae27c0f8c" />

<img width="373" height="504" alt="image" src="https://github.com/user-attachments/assets/c40c6b0d-148e-47ae-a73b-ec1d36bc5ce2" />

<img width="371" height="510" alt="image" src="https://github.com/user-attachments/assets/c0131536-4ffc-4c7d-a5e2-5bbe915f5dea" />

<img width="371" height="510" alt="image" src="https://github.com/user-attachments/assets/206852ca-cac2-4fa3-9fe5-601cbf4687bb" />

<img width="372" height="514" alt="image" src="https://github.com/user-attachments/assets/72a4eb77-0861-4ec1-8e3a-dc7c285ea33b" />

<img width="371" height="511" alt="image" src="https://github.com/user-attachments/assets/ba533de7-c9dd-4d93-aa2b-9a099f278f0d" />

<img width="375" height="515" alt="image" src="https://github.com/user-attachments/assets/f525e01a-0396-41b8-ae56-4126fcee15cf" />

<img width="374" height="514" alt="image" src="https://github.com/user-attachments/assets/c0b30881-c751-4c5d-9c58-d7ea046c8843" />

### **Actual Response**

The permissions for The Cool Document are as follows:

* For SYSTEM, it's Allow on **Full Control, Modify, Read & Execute, Read, and Write**
* It is the same for the Administrators and Users

The Permissions for The Other Document are as follows:

* For SYSTEM, it's Allow on **Full Control, Modify, Read & Execute, Read, and Write**
* For Administrators and Users, it's the same as well
* kerry.allen-hi is now present, it still has the same permissions as SYSTEM

## Question 6

While still logged on as the new user, open the file you encrypted in question 2, as the administrator.

What happens? Why do you believe you got these results?

<img width="708" height="563" alt="image" src="https://github.com/user-attachments/assets/d3e40673-6ce4-4f6c-ba8f-a6a54a0dc370" />

### **Actual Response**

When I tried opening **The Cool Document**, I was given a window saying **"Access is denied"**. The reason I was met with this is due to the fact that **kerry.allen-hi** doesn't have the right permissions to view this file, matter of fact, it doesn't have ANY permissions to view it. Inside of properties for this document, kerry.allen-hi isn't shown, only for the document I had made for the new account.  Also, EFS only allows access to the specific user's account that created the file. As the encryption certificate is account based, not group or system based.

## Question 7

Log off as the new user, log back on as the administrator, and open the file you encrypted in question 4, as the new user.

What happens? Why do you believe you got these results?

<img width="792" height="630" alt="image" src="https://github.com/user-attachments/assets/f6b5f5ff-99b7-4cb1-9d66-63d4250376e6" />

### **Actual Response**

When I tried opening **The Other Document** as the administrator account, I was met with another **"Access is denied."** message. As stated above, this is due to Administrator not having the right perms, as EFS is tied to a person's account rather than a group or system. So if the administrator doesn't have the right certificate or key to open the file, then EFS won't allow them to access the contents.
