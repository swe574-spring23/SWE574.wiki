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

## Draft Requirements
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

• Admins should be able to remove posts that violate the space policy requirements.

• Admins should be able to remove members who violate the space policy requirements.

• Admins should be able to warn users who repeatedly violate the space policy requirements.

• Admins should be able to promote members to admin status.

• Admins should be able to change the space name and description.

• Admins should be able to change the recommended posts and members for the space.

• Admins should be able to send notifications to all members of the space.


### [My Account](https://github.com/swe574-spring23/SWE574/wiki/Mockups#my-account)

• Users shall be able to get recommendations.

• Users shall be able to get a badge based on predefined accomplishments. 

### [Search](https://github.com/swe574-spring23/SWE574/wiki/Mockups#search)

**Search Functionality:** The system should give users the ability to search for content using keywords related to posts, spaces, post tags and annotations.
This feature will enable users to quickly find the post or space they need.

**Post Recommendations:** The system shall have the capability to recommend relevant posts to users. This feature will help users discover new content and will end up the system become more engaging.

**Space Recommendations:** In addition to post recommendations, the system shall also recommend relevant spaces to users based on their user profiles.
This feature will help users find communities of people with similar interests.

# Non-Functional Requirements
### Usability & Performance
1.	All pages on the website shall be loaded within 5 seconds for at least %99 of the users.
2.	The website shall have the capacity for at least 5.000 logged-in users at any given time.
3.	The website must have at least  95% uptime.
4.	The application must be scalable enough to support 100.000 visits at the same time while maintaining its optimum performance.
### Security
1.	The password information shall never be visible at any page of the website.
2.	The username and password records shall not be viewed or updated by unauthorised users.