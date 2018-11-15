![](https://gyazo.com/9e1369bd440d1307cfa86de5d9a389fb)
# **1. INTRODUCTION**🐱‍👓

***

# 1.1) _**Purpose**_
- For years we have squandered and fell victim to password theft and all the terrible mishaps that stem from that carelessness. In this new day and age the criminals are adapting and turning to **cyber crime** more than ever and your first line of defense against them is a solid password. No. Not just a solid password, an unbreakable strong password and a safe vault to store them in since we as humans are prone to forgetfulness and mistake, the _**SketchPass**_ luckily does not do that.


# 1.2) What is it?

* The **SketchPass** is a web based application used for storing/generating passwords.

* It uses a sketch based protection format to safeguard the list of passwords that you care about. 
(e.g. - You draw a cat as your "sketch pass" then you use that same sketch, to be able to reenter your password vault.)

# 1.3) _**Overview**_

* This wiki will extensively go over the various compartments, functions, and clientele/user experience to be undergone with this sophisticated project. This wiki will give a skeletal overview of the dependencies and prime objects that our team will bring to fruition in the numerous stages of development. 


# **2. DESCRIPTION**📜
***
# 2.1) _**Project Components**_
There are three main components of this project that are to be appraised: **the client**, **database**, and the **GUI**. 

<strong>2.1.1) The Client</strong>
* The client is the most valued component to be considered every step of the way of this project. This user-interactive process needs to feel like an investment in self-security and offer complete reassurance. The client has the role of visiting the project's web domain where he/she will be able to see all of the statistical reasoning and logic behind needing to safely store and generate tougher passwords for his/her daily web life. There is nothing more assuring than statistical rationalizing, in the famous words of rap artist/businessman Jay Z:
>"Men lie, Women lie,
>numbers don't.".


From the domain the user should be able to register for an account and create a sketch based password to guard his valuables. There is only one type of user and that is the one registering and saving his/her passwords.

<strong>2.1.2) Database</strong>
* The database needs to be sturdy and efficient for the purpose of storing their valuable information as well as reliably time responsive. This will store user accounts as well as several different categories/filters of sensitive information for the client/user.

<strong>2.1.3) GUI</strong>
* The graphical user interface needs to be inviting with a very recognizable logo to distinguish it from anyone else. The color scheme needs to be psychologically registering the correct themes within the user. For example McDonalds heavily uses the color red to evoke a sense of hunger and food. Our domain will have colors that will convey a sense of confidence, trust, sophistication, and security. To achieve this we can deploy different blue hues, shades of black, and orange tints in a tasteful manner for the user. As previously mentioned we will use stats to persuade the user to join us. We will also utilize a cozy domain format and a slick/fluid way of traversing the page. 


# **3. INTERFACE REQUIREMENTS**💻
***
# 3.1) _**Interface Features**_
* Front homepage, registration/sign in page, create sketchpass/ password generator, etc etc

### **_A._**
![Front Main Page](https://media.discordapp.net/attachments/489219311676686364/496198748804874240/wireframe_main_1.PNG?width=363&height=586)
* This is the front main page, the attention grabber that will sell our idea to the user and assure a safe and secure experience in safeguarding their passwords. 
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

* This is the port for auto generating a new password.
***


# Functional Requirement 3.2
2.1.1 User Class 1 – The User 
3.2.1.1 Functional requirement 1.1 
**ID: FR1 **
TITLE: User Registration
DESC:  A user should have the ability to register for an account using an established email and by creating a password via the SketchPass password draw prompt.
RAT: In order for the user to register for a SketchPass account.
DEP: None 

3.2.1.2 Functional Requirement 1.2
**ID: FR2 **
TITLE: User Log-In
DESC:  Once a user has created an account with all the requirements filled in they have the ability to log-in to the SketchPass account.
RAT: In order for a user to log-in to their SketchPass account.
DEP: FR1

3.2.1.3 Functional Requirement 1.3
**ID: FR3**
TITLE: Retrieve Password
DESC: Given the user has created a SketchPass account they should have the ability to retrieve their password.
RAT: In order for a user to retrieve their SketchPass account password. 
DEP: FR1

3.2.1.4 Functional Requirement 1.4
**ID: FR4** 
TITLE: Edit Account Information
DESC: Given that the user in logged in the user should be able to edit their account information such as their Sketchpass password and email that they used to register.
RAT: In order for a user to edit their account information.
DEP: FR2

3.2.1.5 Functional Requirement 1.5
**ID: FR5**
TITLE: Store Password in SketchPass
DESC: Given that a user is logged in the user should be able to store a Password through the website. The user should must provide the url, website name, username, description, category, and the password.
RAT: In order for the user to store a password on the website.
DEP: FR2

3.2.1.6 Functional Requirement 1.6
**ID: FR6**
TITLE: Edit/Delete Stored Password in SketchPass
DESC: Given that  user is logged in the user should be able to edit and save changes or delete a currently existing password for the desired site.
RAT: In order for a user to edit or delete a currently existing sketchpass drawn password.
DEP: FR2 , FR6

3.2.1.7 Functional Requirement 1.7
**ID: FR7** 
TITLE: Using Sketchpass password generator
DESC: Givent  A user should be able to log-in to their given site of choice using sketchpass to generate the password to be put into that sites login if a sketch has been created for that site.
RAT: In order for a user to use sketchpass as a password generator for a certain site.
DEP: FR2

3.2.1.8 Functional Requirement 1.8
**ID: FR8**
TITLE: Sort Passwords on SketchPass
DESC: Given the user is logged the user should be able to sort his existing passwords alphabetically, category, and by their date created.
RAT: In order for a user to sort their passwords.
DEP: FR2

3.2.1.9 Functional Requirement 1.9
**ID: FR9**
TITLE: Search Passwords on SketchPass
DESC: Given the user is logged the user should be able to search for an existing password by the providing the websites name.
RAT: In order for a user to search for a password based on website name.
DEP: FR2

3.2.1.10 Functional Requirement 1.10
**ID: FR10**
TITLE: Search Passwords -No match found 
DESC: If no match is found then the user will be informed that there is no stored password for that website but is kept on the same page where he has to hit the tab to conduct another search
RAT: In order for a user to do a new search for a password if no match is found.
DEP: FR2,FR9

3.2.1.11 Functional Requirement 1.11
**ID: FR11**
TITLE: Copy password / Copy Username 
DESC: Given the user is logged the user should be able to copy the username and password and will be alerted by the website that he has copied either username/password to his clipboard
RAT: In order for a user to search for a password based on website name.
DEP: FR2




# **4. DIAGRAMS**📈
***
**Use Case Diagram**

![Use Case](https://media.discordapp.net/attachments/489219311676686364/496805990545621002/Basic_Use_Case_Diagram.png?width=838&height=670)

**This maps out the overall flow the user will experience with this project. 


**Class Diagram**
![Class Diagram] (https://gyazo.com/9e1369bd440d1307cfa86de5d9a389fb)

# **5. Tools**🛠
 

* **_We will use several different languages, both front end and back end, to integrate together to be able to make a versatile project _**

* We will explore and possibly utilize the following **concepts**.

- Creating/drawing software 
- UI features 



* We will explore and possibly utilize the following **languages**. 

- HTML 
- CSS 
- Javascript
- p5.js
- Django
- Python (Version 3) 
- as of (9/13) (we will continue to update and evolve here)


***
# **6. OVERALL OBJECTIVE**🏁🛫

* Make this work and pass 150 with flying colors and put a smile on Liu's face.