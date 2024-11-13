Table of Contents
=
- [1. Project requirements](#1-Project-requirements)

- [2. Infographic](#2-Infographic)

- [3. System design](#3-System-design)
   - [3.1 Deployment view](#31-Deployment-view)
   - [3.2 Implementation view](#32-Implementation-view)
   - [3.3 Data Model](#33-data-model)

- [4. Usability Analysis](#4-Usability-analysis)

- [5. Future work](#5-Future-work)

- [6. Repository](#6-Repository)

- [7. Video](#7-video)

- [8. Project management](#8-project-management)


# 1 Project requirements
| UID  | Requirement Description | Developed (Yes / No)                                                                                                                                             |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|----|
| FR01 | If the user wants to see the ranking of the top 250 cities then the web app must provide the user with the ability to rank from 1 to 10 the cities to constantly adjust the ranking. | YES |
| FR02 | If the user wants to rate a city the web app must provide the user the ability to write the reviews using different characteristics.                                 | YES |
| FR03 | If a user wants to respond to other user’s ratings the web app could allow the user to complement or help the other users by sharing their own experience or comments. | YES |
| FR04 | If the user wants to browse the site without registering the web app should allow browsing as a guest without the need of an account if the user does not wish to access additional functionalities. | YES |
| FR05 | If security needs to be improved the authentication system could implement to ensure data privacy and security ensuring no password leakage.                         | YES |
| FR06 | If the user wants to create a travel route the web app must provide tools for route planning and customization.                                                     | YES |
| FR07 | If the user wants to save a travel route the web app should allow the user to save own routes or routes created by other users.                                     | YES |
| FR08 | If artificial intelligence is used for recommendations the web app must suggest new cities based on user preferences.                                              | YES |
| FR09 | If the user wants to search for cities the web app must provide search filters by criteria to cities such as continent, size, rating, among others.                 | YES |
| FR10 | If the user wants to access detailed information about a city the web app must query the database to display details and relevant updated data.                     | YES |
| FR11 | When the information of a city is updated in the database the notification system could notify users interested in that city to keep the users informed of changes or news. | NO |
| FR12 | If the user needs to browse the page the web app must provide an efficient search bar that facilitates navigation throughout the page and takes no more than 5 seconds to return results. | YES |
| FR13 | If the user wants to access the site the web app should show a clear and accessible main menu.                                                                     | YES |
| FR14 | When the user wants to see the "City of the day" the web app won’t use artificial intelligence to recommend a city based on important event in the place.           | YES |
| FR15 | If the user wants to see specific rankings the web app should offer more detailed rankings, such as the top 50 by continent using the same ranking system.          | NO |
| FR16 | If the user wants to modify a travel route the web app should provide an option to add or remove cities from planned routes.                                        | YES |
| FR17 | If the user enter in the website, the web application should provide a style for every page.                                        | YES |

# 2. Infographic
![Travelrate](https://github.com/user-attachments/assets/d1eb3f10-771e-4d79-bed4-832dc67b9222)
- Watch it [here](https://www.canva.com/design/DAGWMdsD1NY/9E48D7WHbgmZZ3sp3M9qTw/edit?utm_content=DAGWMdsD1NY&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# 3. System design
## 3.1 Deployment view
![Diagrama sin título](https://github.com/user-attachments/assets/51136dc6-084b-473b-9ba1-22a85ad93e84)
- See the model [here](https://app.diagrams.net/#G1aVcM926P5WvedM0dhtuKxjFp5jGvAZfx#%7B%22pageId%22%3A%22GkCrJs4gbzh0Ej0KVgI3%22%7D)

## 3.2 Implementation view
![image](https://github.com/user-attachments/assets/182d0e57-f785-4252-a6dd-eeb64950e0a2)
- See the model [here](https://drive.google.com/file/d/1aVcM926P5WvedM0dhtuKxjFp5jGvAZfx/view?usp=sharing)

## 3.3 Data model
![svg](https://github.com/user-attachments/assets/748b9607-032c-457d-8d26-81d551cf0bfb)

- See the model [here](https://app.genmymodel.com/api/projects/_tvoZ0G93Ee-m5L2WiEAA5A/diagrams/_tvoZ0m93Ee-m5L2WiEAA5A/svg)

# 4. Usability Analysis
| Comment / Observation  | Possible improvement action | Developed (Yes / No)                                                                                                                                             |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|----|
|It could be useful that when you modify a route with IA help it update the description with the new citifies | If the user wants to see the route with a modification the web app could provide the route with the information updated with the new cities and also provide a IA recommendation with that new info.| YES |
|It could be useful that when the page is loading you could see it more easily. | If the user enter in a section like IA recommendations the web app should show an emergent page that shows it´s loading. | NO |
|A very helpful platform, which makes it easier to get to know different tourist sites. | If the user enter in the routes a map could be shown with the cities.| NO |
|Good and interesting recommendations based on culture and history and user-friendly interface. | The site should allow in the criteria part that the user enter their own criteria.| NO |

# 5. Future work
For the next steps of TravelRate we had some ideas of improvements we can have:

| UID  | Requirement Description                                                                                                                                           |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FRidea1 | When the information of a city is updated in the database the notification system could notify users interested in that city to keep the users informed of changes or news. |
| FRidea2 | If the user wants to see specific rankings the web app should offer more detailed rankings, such as the top 50 by continent using the same ranking system. |
| FRidea3 | If the user wants to see more cities, the app should have more cities in their data base. |
| FRidea4 | If the user wants to modify an IA generated route, the modifications must be done and generate the route again. |
| FRidea5 | If the user wants to make a route based on the city of the day the app should provide the tools to make it. |

# 6. Repository
- See the code [here](https://github.com/juanda151005/Proyecto-integrador-1)

# 7. Video
- [Click Here](https://www.youtube.com/watch?v=t6PqaHVDz4E)

# 8. Project management
- Weekly meetings
   1. [Weekly 13: 2024-10-23](Weekly13.md)
   2. [Weekly 14: 2024-10-30](Weekly14.md)
   3. [Weekly 15: 2024-11-06](Weekly15.md)
- See sprint retrospective [here](Retrospective4.md)
- See backlog [here](https://github.com/users/juanda151005/projects/3/views/4)
- See presentation [here](https://www.canva.com/design/DAGTrxkAPIE/vLYU_2doK8Q71Ob2SM-y3Q/edit?utm_content=DAGTrxkAPIE&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) 