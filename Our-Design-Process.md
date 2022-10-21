# Promotional Materials

Mungus Instagram Link:

https://instagram.com/culturally_mungus?igshid=NzNkNDdiOGI=

Presentation Slides Link:

https://docs.google.com/presentation/d/1G7-rpWk7vWFlpJPs1WEohPlCHHwg_Qem-r2hlUsRTwo/edit?usp=sharing

Conference Poster:

<img width="900" alt="Screen Shot 2022-10-20 at 11 17 21 am" src="https://user-images.githubusercontent.com/88064178/196834560-718b9da8-901d-437f-ba83-74c93fafb49c.png">


![image](https://user-images.githubusercontent.com/109805074/196888905-6d562a3b-8880-4ea4-9443-42d8dacaae7d.png)

# Prototype Link

User will require cloning of this git repo before opening up the html files.

Go into command prompt/ terminal.
Type in "Git Clone https://github.com/a-siroki/mongus.git" - This should clone the latest repository and allow you to open up the web application. - Alternatively, you can download the entire repository by clicking "Code" and selecting the download zip file.
Upon unzipping the file, open the index.html.
Please make sure that all details of the form is completed before submitting to the next form. Your name will be a key aspect of the implementation of the prototype. Without this, the web application WILL NOT WORK properly.

# Summary 
Many international students tend to struggle with cultural integration into local culture as they often fail to make local Australian friends. Similarly, many local students who have just enrolled at a university struggle to find new friends, particularly at the beginning of their university journey. 

Our research suggests that people in the university setting form long term friendships based on common interests or goals, ranging from classroom coursework to personal hobbies and achievements. We leverage these insights to bring a novel solution to the market, aiming to provide international and local students with an opportunity to develop relationships with each other from their first day at the university.

Mungus is an instant messaging social platform designed for incoming international and local students. The app consolidates students of different backgrounds, languages and ethnicities by automatically allocating students into group chats based on their hobbies and interests with relevant data captured as a compulsory survey during the sign-up process. 

To increase the probability of active chatting in the group chats, the compulsory survey captures data related to each user’s social skills such as leadership ability and level of extrovertness to identify and designate a team leader (admin) for each group chat, responsible for maintenance of the allocated group chat. To further stimulate chat activity, gif notifications and local community event notifications are automatically pushed into the chat on a regular basis. 

To leverage Mungus capabilities, we advise the university to make the sign-up process mandatory for all incoming students during the welcome week. 

# Process
**How did you tackle this problem?**

**Narrative/Theme**
_The Mungus solution was created to help international students culturally integrate into the University of Queensland through a selection & sort-themed chat function._

**Nodes**
1. Filling out the google forms
1. Interacting in the group-chat 
1. Sending each other gifs & events
1. Attending in-person events with group members

**Trajectory**
1. Filling out google forms
1. Being placed in a group with the most common sets of interest
1. Interacting with individuals in the group
1. Attending in-person events with group members
1. Creating friendships over the course of the semester
1. Culturally integrated into the UQ ecosystem

**Tools**
* Participant owned: Phone, Tablet, Laptop, Desktop
* Site-owned / introduced: web browser, Mungus website 

**Public face**
* Open and familiar; website & its functions are intuitive to use
* Inclusive; every function is inclusive to a broad ranged audience
* Interactive and engaging ; functionality is created to drive engagement amongst participants

**Limitations**
1. Cannot force human interaction, can only guide them close to points of interaction
1. Testing final prototype would require a lot of time and resources therefore the simulations are not tested more all cases & could present test case bias.
1. Initially began with an event-driven solution which will host an in-person event for international students to meet other students, however, this failed to find sources of inspiration for participation
1. Then transitioned to monetary incentives for cultural integration, but this meant that the relationships were not created organically and were highly dependant on the incentive
1. Finally evolved into a solution which sorts all new UQ students according to interests, background and language proficiency & placed them into group chats.

**Design Evolution** 
* **Low fidelity prototype**: the goal was to sketch initial thoughts on a paper and evaluate the concept with the users
* **Medium fidelity prototype**: primary prototype which was used to evaluate usability issues
* **Chat simulation**: secondary prototype to simulate environment where participants formed groups based on common interest
* **High-fidelity prototype**: an MVP based web application that is consistent with the system requirements derived from research and user needs

# Prototype

## Initial Prototype
We used several different [storyboards](https://github.com/a-siroki/mongus/wiki/Appendix#storyboards) to design initial sketches according to the needs of [our user group](https://github.com/a-siroki/mongus/wiki/Ongoing-Documentation#week-9).
 
![image](https://user-images.githubusercontent.com/109805074/196978586-50bd2c5f-875b-4d0d-bac9-3f66b446cece.png)

_Storyboard of one of the regular users_

As seen in Figure 1, we made a low-fi prototype in order to quickly visualise the concept and present it to our target users early in the process. The purpose of this was to see if our target users would use and find value in such an application. This also helped us make future design decisions such as ideating on user interface.

![image](https://user-images.githubusercontent.com/109805074/196886348-637a3004-13e8-46ba-bdc6-0c5c86d5d647.png)

_Figure 1: Sketch of the initial prototype_

## Figma & Simulations
As seen in Figure 2 [Medium-Fidelity Prototype](https://www.figma.com/file/fTkx7TTr3qphHhpnqMhANK/TeamMongus-Project?node-id=0%3A1) was introduced to further improve usability and design of an interface according to the user needs 

![image](https://user-images.githubusercontent.com/109805074/196886715-3d88abda-f17b-4ec3-8548-48b58aea7468.png)

_Figure 2: Medium fidelity prototype we used to test and improve our concept from usability perspective_

As Figure 3 indicates, we needed to create an [interactive chat simulation](https://github.com/a-siroki/mongus/wiki/Ongoing-Documentation#stand-up) to prove that the concept works. We simulated the experience to test the effectiveness of our concept using a Discord server as a chatting platform.
* Based on a common interest, in this case being CSGO we found 5 volunteers, three international students and two local students and placed them in a discord chatting channel together.
* We found that our concept worked, the users were actively interacting/chatting and the simulated ChatBot worked to spark up conversations when it died down.

![image](https://user-images.githubusercontent.com/109805074/196887125-b83076e3-793d-4277-89dc-b70f05275c58.png)
![image](https://user-images.githubusercontent.com/109805074/196887138-705c9c60-864f-4030-b051-99f029497afc.png)

_Figure 3: Chat simulation using Discord Second prototype was used to test assumptions in relation to our concept._

### User Feedback
**Concept:**
* Introduce a community wall pages for events - not tied to user’s specific interests
* Inform the user that he must sign up with UQ email in the Sign Up process.
* Improve survey questions - provide a clear reasoning for the goal of the survey

**Usability**
* Clear title for the survey page - “Personal Characteristics”
* Add a search bar to search for any group chat
* Make the buttons larger, interactive (Hover effect) and more colourful
* Make group icons interactive - add a Hover effect


## Iterated Prototype - Web Application 
Final version of the prototype was built from insights collected during user testing session, chat simulation, interviews and observations. We used it to conducted final user testing session for this sprint.

![image](https://user-images.githubusercontent.com/109805074/196892885-220a87f7-92ad-40c4-85c2-d89746396e77.png)

_Final prototype in the form of a web application_

### User Feedback
We conducted [a user testing session](https://github.com/a-siroki/mongus/wiki/User-Testing-Session-Data) to evaluate our concept from two perspectives. The goal was to improve the overall satisfaction from using the app. 
* **Firstly**, we identified [usability issues](https://github.com/a-siroki/mongus/wiki/Ongoing-Documentation#user-testing-session-summary) in the design
* **Secondly**, we evaluated the eligibility of the concept in terms of [perceived value](https://github.com/a-siroki/mongus/wiki/Ongoing-Documentation#user-testing-session-summary)

## Team Roles

### Sergey Gerasimov
- Research, Interviews, Data Collection and Analysis
- Concept Design and Requirements
- Figma Prototype
- HTML pages for Coded Prototype
- Documentation

### Aleks Siroki
- Academic Research, Interviews, Observations
- User testing sessions
- Testing session analysis and reflection
- HTML, CSS for web application
- Documentation

### Yash Sharma
- User testing in three rounds of interviews
- Data analysis of interviews
- Product research when pivoting 
- Concept design for group chat simulation
- Documentation
- Formed product pitch 

### Caleb Ang
* Observations
* Interviews (Interview Test Plans/ User Interview Analysis)
* Story boarding 
* Personas 
* Framework Analysis breakdown 
* Web application program implication (HTML/CSS)
* User Testing Plan & User testing results analysis 

### Sean Di mario
* Observations 
* Interviews
* Data Analysis/finding insights
* Concept Design
* Personas
* Low-Fidelity Prototype
* Promotional Material
* Poster

### Hazeem bin Suffian
* Observations
* Interviews
* Extracting Insights
* Personas
* Creating Functionality of Web Application (JavaScript)
* Documentation
