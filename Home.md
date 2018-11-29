# **Directory**


<a href="#headers">Introduction</a>
<br>

<a href="#Inter">Interface requirements</a>
<br>

<a href="#FRQ">Functional Requirements</a>
<br>

<a href="#DIA">Diagrams</a>
<br>

<a href="#tools">Tools</a>
<br>
<br>

***

![](https://gyazo.com/9e1369bd440d1307cfa86de5d9a389fb)
<a id="user-content-headers" class="anchor" href="#headers" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"></path></svg></a>
# **1. INTRODUCTION**🐱‍👓




***

# 1.1) _**Purpose**_
- For years, many have fallen victim to password and identity theft due to insecure passwords and the advancement of cracking technologies. Despite the knowledge that a strong password is necessary to prevent against this, often the decision is made to reuse previous passwords or to use simple passwords due to the ability to remember them easier, leading to significant risk. Even with traditional password managers, the problem of having to remember a very long, complicated master password deters many from securing themselves.

# 1.2) What is it?

* The **SketchPass** is a web-based application used for storing/generating passwords.

* It uses a sketch-based master password via a 7x7 grid with a variety of colors in order to safeguard your passwords. Due to the human ability to remember images more than words, this "sketchpass" remains easy to remember yet difficult to crack.
(e.g. - You draw a cat in the grid as your "sketchpass" then you use that same sketch, to log in to your password vault.)

# 1.3) _**Overview**_

* This wiki will extensively go over the various compartments, functions, and clientele/user experience to be undergone with this project. This wiki will give an overview of the project and its components.



<a id="user-content-Inter" class="anchor" href="#Inter" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"></path></svg></a>

# **2. INTERFACE REQUIREMENTS**💻

# 2.1) _**Interface Features**_
* Front homepage, registration/sign in page, create sketchpass/ password generator, subject to change.

### **_A._**
![Front Main Page](https://media.discordapp.net/attachments/489219311676686364/496198748804874240/wireframe_main_1.PNG?width=363&height=586)
* This is the initial plan for the layout
***
### **_B._**

![Register](https://media.discordapp.net/attachments/489219311676686364/496198907970322452/wireframe_register_1.PNG?width=488&height=585)
* Here is will you will register and create your account/sketchpass.

***
### **_C._**

![Or Log In](https://cdn.discordapp.com/attachments/489219311676686364/496198787887267840/wireframe_login_1.PNG)
* You can register or log in
***

### **_D._**

![SketchPass Sketch Log In](https://media.discordapp.net/attachments/489219311676686364/496199120764010498/wireframe_popupdrawingbox_1.PNG?width=502&height=585)
* The pop up screen for drawing your sketchpass.
***
### **_E._**

![User Page](https://media.discordapp.net/attachments/489219311676686364/496198927843065856/wireframe_user_page_1.PNG?width=358&height=586)
* This is the users main page for navigation.
***
### **_F._**

![EditPasswordInfo](https://media.discordapp.net/attachments/489219311676686364/496199037574447104/wireframe_editpassword_1.PNG?width=477&height=585)
* Here you can edit your password info.
***

### **_G._**

![EditAccountInfo](https://media.discordapp.net/attachments/489219311676686364/496199096881643520/wireframe_editaccount_1.PNG?width=459&height=585)
* Edit your account information settings.
***

### **_H._**

![NewPassWordGenerator](https://media.discordapp.net/attachments/489219311676686364/496199006850908160/wireframe_newpassword_1.PNG?width=458&height=585)

* This is for auto-generating a new password.
***

<a id="user-content-FRQ" class="anchor" href="#FRQ" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"></path></svg></a>

# **3. FUNCTIONAL REQUIREMENTS**
# Functional Requirement 3.2
2.1.1 User Class 1 – MyUser 

3.2.1.1 Functional requirement 1.1 
**ID: FR1 **
TITLE: User Registration

DESC:  A user should have the ability to register for an account using an established email and by creating a password via the SketchPass password draw prompt.
RAT: In order for the user to register for a SketchPass account.
DEP: None 
***
3.2.1.2 Functional Requirement 1.2

**ID: FR2 **

TITLE: User Log-In

DESC:  Once a user has created an account with all the requirements filled in they have the ability to log-in to the SketchPass account.
RAT: In order for a user to log-in to their SketchPass account.
DEP: FR1
***

3.2.2 User Class 2 - Application  

3.2.2.1 Functional Requirement 2.1

**ID: FR1 **

TITLE: User Registration

DESC:  A user should have the ability to register for an account using an established email and by creating a password via the SketchPass password draw prompt.
RAT: In order for the user to register for a SketchPass account.
DEP: None 
***

3.2.2.2 Functional Requirement 2.2

**ID: FR2 **

TITLE: User Log-In

DESC:  Once a user has created an account with all the requirements filled in they have the ability to log-in to the SketchPass account.
RAT: In order for a user to log-in to their SketchPass account.
DEP: FR1
***


3.2.2.3 Functional Requirement 2.3

**ID: FR3**

TITLE: Retrieve Password

DESC: Given the user has created a SketchPass account they should have the ability to retrieve their password.
RAT: In order for a user to retrieve their SketchPass account password. 
DEP: FR1
***

3.2.2.4 Functional Requirement 2.4

**ID: FR4** 

TITLE: Edit Account Information

DESC: Given that the user in logged in the user should be able to edit their account information such as their Sketchpass password and email that they used to register.
RAT: In order for a user to edit their account information.
DEP: FR2
***

3.2.2.5 Functional Requirement 2.5

**ID: FR5**

TITLE: Store Password in SketchPass

DESC: Given that a user is logged in the user should be able to store a Password through the website. The user should must provide the url, website name, username, description, category, and the password.
RAT: In order for the user to store a password on the website.
DEP: FR2
***

3.2.2.6 Functional Requirement 2.6

**ID: FR6**

TITLE: Edit/Delete Stored Password in SketchPass

DESC: Given that  user is logged in the user should be able to edit and save changes or delete a currently existing password for the desired site.
RAT: In order for a user to edit or delete a currently existing SketchPass password.
DEP: FR2 , FR4
***

3.2.2.7 Functional Requirement 2.7

**ID: FR7** 

TITLE: Using Sketchpass password generator

DESC: Given  A user should be able to log-in to their given site of choice using SketchPass to generate the password to be put into that sites login if a sketch has been created for that site.
RAT: In order for a user to use sketchpass as a password generator for a certain site.
DEP: FR2
***

3.2.2.8 Functional Requirement 2.8

**ID: FR8**

TITLE: Sort Passwords on SketchPass

DESC: Given the user is logged the user should be able to sort his existing passwords alphabetically, category, and by their date created.
RAT: In order for a user to sort their passwords.
DEP: FR2
***

3.2.2.9 Functional Requirement 2.9

**ID: FR9**

TITLE: Search Passwords on SketchPass

DESC: Given the user is logged the user should be able to search for an existing password by the providing the websites name.
RAT: In order for a user to search for a password based on website name.
DEP: FR2
***

3.2.2.10 Functional Requirement 2.10

**ID: FR10**

TITLE: Search Passwords -No match found 

DESC: If no match is found then the user will be informed that there is no stored password for that website but is kept on the same page where he has to hit the tab to conduct another search
RAT: In order for a user to do a new search for a password if no match is found.
DEP: FR2,FR9
***

3.2.2.11 Functional Requirement 2.11

**ID: FR11**

TITLE: Copy password / Copy Username 

DESC: Given the user is logged the user should be able to copy the username and password and will be alerted by the website that he has copied either username/password to his clipboard
RAT: In order for a user to search for a password based on website name.
DEP: FR2
***

3.2.3 User Class 3 - Website  
3.2.3.1 Functional Requirement 3.1

**ID: FR1**

TITLE: Store Password in SketchPass

DESC: Given that a user wants to store a website on SketchPass the user should be able to by providing the url, website name, username, description, category, and the password.
RAT: In order for the user to store a password on the website.
DEP: N/A
***
3.2.3.2 Functional Requirement 3.2

**ID: FR2**
TITLE: Edit Website Information 
DESC: Given that a user wants to edit a website stored on SketchPass the user should be able to edit either the url, website name, username, description, category, and or the password.
RAT: In order for the user to store a password on the website.
DEP: FR1
***

3.2.3.3 Functional Requirement 3.3

**ID: FR3**

TITLE: Generate Password

DESC: Given that a user wants to edit or add a website on SketchPass the user should be able to Generate a password and providing the desired length, decide if he wants capital letters, symbols, and or numbers.
RAT: In order for the user to generate a password for the website.
DEP: FR1,FR2
***



<a id="user-content-DIA" class="anchor" href="#DIA" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"></path></svg></a>

# **4. DIAGRAMS**📈
***
**Use Case Diagram**

![Use Case](https://cdn.discordapp.com/attachments/489219311676686364/512734276643717139/Use_case_sketchpass.png)

**This maps out the overall flow the user will experience with this project. 


**Class Diagram**
![Class Diagram](https://cdn.discordapp.com/attachments/495026570461708288/517555886982430734/finalfinalclassdiagram.jpg)

***


<a id="user-content-tools" class="anchor" href="#tools" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"></path></svg></a>


# **5. Tools**🛠
* We utilize the following:

- HTML 
- CSS 
- Javascript
- p5.js
- Django
- Python (Version 2.7) 
- as of (9/13) (we will continue to update and evolve here)


***

<a id="user-content-Obj" class="anchor" href="#Obj" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"></path></svg></a>