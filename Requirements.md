#Table of Content:

1- Glossary and Terminology

2- Draft Requirements

3- Elicitation Questions

4- Scenarios

***


## Glossary and Terminology

**User =** User describes people who have registered the website with their valid e-mail and username.

**Post =** Post describes the content that users shares in the system.

**Content=** Content describes the social media information that users have find in their daily social media journey.

**Accomplishments=** Tasks or duties that a user shall undertake.

**Badges=** Indicator of accomplishments.

**Annotations=** Interactive communication feature that enables sharing, commenting, etc.

**Space=** Where users create and/or attends communities gathered around a specific topic and share/view posts.

## Elicitation Questions

- What kind of spaces are you interested in creating or joining?
- How important is it for you to be able to search for spaces by keywords or view recommended spaces?
- What features would you like to see in a space that would make it more engaging or useful for you?
- How do you think moderators should manage spaces and their members?
- What kind of content or behavior do you think should be reported to moderators?
- How important is it for you to have a fast response time when using the Space Feature?
- What do you think about the policy requirements for spaces?
- What do you think about the requirements for admins and moderators?
- How do you think users should manage their own space membership and roles?

## Functional Requirements

### [Annotations](https://github.com/swe574-spring23/SWE574/wiki/Mockups#annotations)

• Users shall be able to highlight a text.

• Users shall be able to annotate a text.

• Users shall be able to make comment on another users' annotation.

• Users shall be able to share annotations.

• Users shall be able to edit annotations they create.

• Users shall be able to delete annotations they create.

• Users shall be able to edit comments under annotations they create.

• Users shall be able to delete comments under annotations they create.


### [Spaces](https://github.com/swe574-spring23/SWE574/wiki/Mockups#spaces)

• Users shall be able to create a Space.

• Users shall be able to join a Space.

• Users shall be able to share a post on a space.

• Users shall be able to see top rated, newest posts in space.

• Users shall be able to see his/her posts shared in space.

• Users should be able to view a list of spaces they have joined.

• Users should be able to view a list of recommended spaces based on their interests and activity.

• Users should be able to search for spaces by keywords.

• Users should be able to view a list of spaces ordered by popularity or activity.

• Users must accept space policy during application.

• Users should be able to view their own space membership status and roles (i.e. member or moderator).

• Users should be able to leave spaces.

• Users should be able to report inappropriate content or behavior within a space to moderators.


### Space Policy Requirements

• Spaces should have a name and description.

• Spaces should have a list of moderators who can manage the space and its members.

• Spaces should have a list of members who have joined the space.

• Spaces should have a list of posts made by members.

• Spaces should have a list of recommended posts based on the interests of the members.

• Spaces should have a list of recommended members based on their interests and activity.

• Space posts must not contain any content that is illegal, harmful, racist, sexist or offensive.

• Moderators must be active and responsive to reports of inappropriate content or behavior within their space.

• Members must be able to report inappropriate content or behavior within a space.

• Spaces that violate the policy requirements may be removed or disabled.

• Company reserves the right to remove or disable spaces that violate the policy requirements at any time.

### Space Admin Requirements

• Admins can create space policies.

• The admin should have a good understanding of the application's architecture, including the various components, modules, and dependencies.

• The admin should be familiar with the codebase of the application and be able to read and understand the code to identify the root cause of any issues.

• The admin should be proficient in debugging tools and techniques to identify and resolve issues in the application code.

• Admins should be able to remove posts that violate the space policy requirements.

• Admins should be able to remove members who violate the space policy requirements.

• The admin should be an active listener and pay attention to the user's concerns to provide an appropriate solution.

• Admins should be able to warn users who repeatedly violate the space policy requirements.

• The admin should have a thorough understanding of the application's features, functions, and capabilities to be able to answer user questions and provide guidance.

• Admins should be able to promote members to admin status.

• The admin should establish clear guidelines for acceptable behavior on the application and ensure that all users are aware of these guidelines

• The admin should monitor user activity on the application and identify users who violate the guidelines.

• Admins should be able to change the space name and description.

• Admins should have the ability to communicate effectively in multiple languages to provide support to users from different regions.

• Admins should be able to communicate effectively with other team members and users of the application.

• The admin should have access to system monitoring tools to monitor the application's performance and identify any bottlenecks or issues in real-time.

• Admins should be able to change the recommended posts and members for the space.

• The admin should communicate clearly and concisely to avoid any confusion or miscommunication.

• Admins should be able to send notifications to all members of the space.

• The admin should provide users with education and training on fraud prevention best practices, such as password management, phishing prevention, and social engineering awareness

• The admin should monitor compliance with relevant laws and regulations related to fraud prevention

• The admin should regularly monitor the application's performance, including its speed, response time, and availability, to ensure that it is functioning correctly.

• The admin should analyze user behavior to identify suspicious activities, such as multiple account creation 

• The admin should continuously monitor the new technology's performance and identify areas for improvement to optimize its functionality.

• The admin should ensure that the new technology is compatible with the existing infrastructure, including software and hardware components.

• The admin should analyze the cost of implementing new technology, including licensing fees, hardware requirements, and personnel costs.

• The admin should regularly monitor the progress of the project and adjust plans as needed to ensure that the deadlines are met.

• The admin should have excellent time-management skills and be able to prioritize tasks based on their importance and urgency.


### [My Account](https://github.com/swe574-spring23/SWE574/wiki/Mockups#my-account)

• Users shall be able to get recommendations.

• Users shall be able to get a badge based on predefined accomplishments. 

### [Search](https://github.com/swe574-spring23/SWE574/wiki/Mockups#search)

• The system should give users the ability to search for content using keywords related to posts, spaces, post tags and annotations.

• The system shall have the capability to recommend relevant posts to users.

• The system shall also recommend relevant spaces to users based on their user profiles.

### [Badges](https://github.com/swe574-spring23/SWE574/wiki/Mockups#my-account)

• Users shall be able to earn a badge.

• Users shall be able to earn different types of badges.

• Users shall be able to learn the criteria required to earn a badge.

• Users shall be able to see the earned badges on user profiles.

• The badges shall have a meaningful name.

• The badges shall have a description.

• The badges shall have an image.

• The system shall notify the user when a badge is earned.

## Non-Functional Requirements
### Usability & Performance
1.	All pages on the website shall be loaded within 5 seconds for at least %99 of the users.
2.	The website shall have the capacity for at least 5.000 logged-in users at any given time.
3.	The website must have at least  95% uptime.
4.	The application must be scalable enough to support 100.000 visits at the same time while maintaining its optimum performance.
### Security
1.	The password information shall never be visible at any page of the website.
2.	The username and password records shall not be viewed or updated by unauthorised users.

