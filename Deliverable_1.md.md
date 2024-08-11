Table of Contents
=
- [1. Introduction](#1-introduction)
   - [1.1 Purpose](#11-purpose)
   - [1.2 Scope](#12-scope)
   - [1.3 Product Overview](#13-product-overview)
      - [1.3.1 Product perspective](#131-product-perspective)
      - [1.3.2 Product functions](#132-product-functions)
      - [1.3.3 User characteristics](#133-user-characteristics)
      - [1.3.4 Limitations](#134-limitations)
   - [1.4 Definitions](#14-definitions)

- [2. References](#2-references)

- [3. Specific requirements](#3-specific-requirements)
   - [3.1 External interfaces](#31-external-interfaces)
      - [3.1.1 User Interface](#311-user-interface)
      - [3.1.2 Data Interface](#312-data-interface)
      - [3.1.3 Communication Interface](#313-communication-interface)
   - [3.2 Functions](#32-functions)
   - [3.3 Usability requirements](#33-usability-requirements)
   - [3.4 Performance requirements](#34-performance-requirements)
   - [3.5 Logical database requirements](#35-logical-database-requirements)
   - [3.6 Design constraints](#36-design-constraints)

- [4. Video](#4-video)

- [5. Project management](#5-project-management)


# 1. Introduction
## 1.1 Purpose
The purpose of the TravelRate: Your Global Travel Guide website is to offer a comprehensive platform for travelers looking for diverse opinions on cities and tourist attractions. This website will allow users to explore their preferred travel destinations, access a list of the 250 most rated cities by travelers around the world, and create and save their own personalized travel routes. TravelRate also aims to collect and present opinions from a wide variety of travelers, facilitating a more efficient and comprehensive search for the ideal destination, saving time and effort in the travel planning process.
## 1.2 Scope
**a) Product Name:**

**TravelRate:** A Python and Django-based web platform that facilitates the exchange of talent between workers and companies.

**b) Product Features:**

The TravelRate platform will allow users (travel and sightseeing enthusiasts) to share their experiences of the places they have visited. Key features include:

- **City Ratings:** Users can rate cities they have visited based on parameters such as security, gastronomy, etc.
- **Respond to Reviews:** Users can respond to the reviews of other users to help and/or complement the reviews.
- **Create Travel Routes:** Users can create new travel routes they have done or want to do, rate them, and post them.
- **Save Travel Routes:** Users can save their own travel routes or those of other users that they have made or want to make.

**c) Software Application:**

The TravelRate platform will be applied in tourist and traveler environments, connecting the best tourist places for every taste. It connects people from different sectors and geographic regions who like to visit new places and explore the world.

**Benefits:**

- **Personalized Travel Recommendations:** TravelRate connects users to tourist spots tailored to their preferences, ensuring that each user finds destinations that match their interests, whether it's adventure, relaxation, culture, or cuisine.
- **Networking Opportunities:** The platform connects people from diverse sectors and regions, fostering a community of like-minded travelers who can share experiences, tips, and recommendations.

**Objectives and Goals:**

- **Foster a Global Travel Community:** Connect travelers from different regions and sectors to promote cultural exchange and shared experiences. Build an active community of users who engage in discussions, share tips, and collaborate on travel plans.
- **Enhance User Experience:** Provide personalized recommendations to users based on their preferences and travel history.
- **Achieve a user satisfaction rate of 90%** by regularly gathering feedback and implementing improvements.
- **Ensure that 80% of featured destinations** have user-generated content, such as reviews and photos.

**Consistency with Higher Level Specifications:**

To ensure that TravelRate meets overall business objectives, such as increasing user participation, improving user satisfaction, and providing accurate information on tourist sites.

## 1.3 Product Overview

### 1.3.1 Product perspective
TravelRate will be designed to provide diverse and detailed opinions about cities and tourist attractions to travelers around the world. Through a combination of AI and user-generated content, TravelRate seeks to change the way people plan their trips, offering personalized tools and valuable resources to maximize the travel experience. For its development, programming languages such as HTML and CSS will be used for the frontend part and Django for the management of the backend. We also have planned to include OpenAI's chatGPT to give recommendations to the users and help them plan their trip.

### 1.3.2 Product functions
The website will:

- Show the top 250 cities according to travelers around the world.

- Save and show reviews from different travelers.

- Allow to explore diferent destinations.

- Allow to create custom travel routes.

- Give recommendations and help in planning through the use of AI.

### 1.3.3 User characteristics
The target group of the website are people who are passionate about travel and discovering new places. These users want to explore unique and authentic tourist destinations, and are looking for enriching experiences that expand their cultural knowledge. In addition, they want to be well informed about the destinations they visit, including historical, cultural, and practical facts about the sights. This group also appreciates personalized recommendations based on their specific interests, whether it's food, adventure, art, or history. They are looking for a reliable tool that offers them accurate and up-to-date information, to plan their trips efficiently and enjoy each experience to the fullest. In short, our users are curious and demanding travelers, who seek to maximize their enjoyment and knowledge in each destination they visit.
### 1.3.4 Limitations
Some of the possible limitations that could be had during the development of the website would be:

- Quality and Reliability of Reviews: Ensuring that reviews and ratings are genuine and of quality can be a challenge. Fake or malicious reviews could affect the credibility of the platform.

- Diversity of Opinions: Collecting opinions from a wide variety of travelers can be difficult, especially in less popular destinations. This could limit the wealth of information available to some places.

- Data Update: Keeping up-to-date information about destinations and tourist attractions can be complicated and time-consuming and resource-intensive, especially if it's an extensive list of cities and places.

- Internet Connection Dependency: The full functionality of the platform may depend on an internet connection, which could be a limitation for travelers in areas with limited connectivity.

## 1.4 Definitions
- **AI:** Artificial Intelligence. The simulation of human intelligence processes by machines, especially computer systems.
- **API:** Application Programming Interface. A set of protocols and tools for building and interacting with software applications.
- **CSS:** Cascading Style Sheets. A style sheet language used for describing the presentation of a document written in HTML or XML.
- **Django:** A high-level Python web framework that encourages rapid development and clean, pragmatic design.
- **FR:** Functional Requirement. A specific behavior or function that the system must be able to perform.
- **GDPR:** General Data Protection Regulation. A regulation in EU law on data protection and privacy in the European Union and the European Economic Area.
- **HTML:** Hypertext Markup Language. The standard markup language for creating web pages and web applications.
- **HTTPS:** Hypertext Transfer Protocol Secure. An extension of HTTP that is used for secure communication over a computer network within a web browser.
- **SRS:** Software Requirements Specification. A document that describes the intended purpose, functionalities, and environment of software to be developed.
- **Authentication System:** A security process that ensures that users are who they claim to be, typically involving the use of usernames and passwords.
- **Backend:** The server-side part of a web application, responsible for managing the database, application logic, and server configuration.
- **Frontend:** The client-side part of a web application, responsible for the user interface and user experience.
- **OpenAI's ChatGPT:** An advanced AI language model developed by OpenAI, used for generating human-like text based on input prompts.
- **Ranking System:** A system that orders items (such as cities) based on criteria such as user ratings or other measurable factors.
- **Route Planning:** The process of designing and organizing an itinerary or sequence of destinations to be visited.
- **Search Filters:** Tools that allow users to narrow down search results based on specific criteria such as location, rating, or size.
- **Travel History:** A record of places a user has visited, stored within their profile for reference or sharing.
- **User-Generated Content:** Content created and shared by users of a platform, such as reviews, ratings, or comments.

# 2. References
## Sample input/output formats

### Input
---
#### User registration form:
Input: Name, email, password, travel interests (optional).<br>
Validations: Password with a minimum of 8 characters, including at least one uppercase letter, one lowercase letter, one number and one special character.

```json
{
  "name": "John Doe",
  "email": "johndoe@example.com",
  "password": "P@ssw0rd",
  "interests": ["historical", "beach", "adventure"]
}
```

#### Posting city reviews:
Input: user ID, city ID, rating, comments.
```json
{
  "userId": "12345",
  "cityId": "67890",
  "rating": "4.5",
  "comments": "Great city with a rich history and vibrant nightlife."
}
```

### Output
---
#### User profile:
Output: profile information, travel history, saved routes.
```json
{
  "name": "John Doe",
  "email": "johndoe@example.com",
  "travelHistory": [
    {
      "cityId": "67890",
      "cityName": "Rome",
      "visitedDate": "2023-06-15"
    }
  ],
  "savedRoutes": [
    {
      "routeId": "001",
      "routeName": "Italian Heritage",
      "cities": [ "Rome", "Florence", "Venice" ]
    }
  ]
}
```
#### City search results:
Output: List of cities with summary information, including average rating and number of reviews.
```json
{
  "cities": [
    {
      "cityId": "123",
      "cityName": "Paris",
      "averageRating": 4.7,
      "reviewsCount": 2000
    },
    {
      "cityId": "456",
      "cityName": "New York",
      }, { "averageRating": 4.5,
      "reviewsCount": 1500
    }
  ]
}
```
## Background information
Different tools are planned to be used for the development of the project.
- More than 80% of travelers prefer to plan their vacations entirely online, according to the latest Hilton Global Trends Survey.
- The vast majority of travelers (around 90%) search online to choose destinations, accommodations, activities and transportation.
- Images, videos and online reviews have a major impact on travelers' decisions.
- Online booking pages have grown by about 28.3 percent in the first quarter of 2024.
---

[1] Page with statistics about tourism trends and types https://www.barcelo.com/pinandtravel/en <br>
[2] Use of AI for personalized recommendations Justified by the need to offer more relevant travel experiences tailored to individual user preferences
- Google maps API [Link](https://developers.google.com/maps/apis-by-platform?hl=es-419)
- OpenAI API [Link](https://platform.openai.com/docs/overview)

## Description of the problem to be solved.

- Lack of authenticity in travel reviews: Many platforms have biased or sponsored reviews. TravelRate seeks to provide authentic reviews from a diverse community of travelers.

- Difficulty in planning customized trips: Travelers often find it challenging to organize routes and activities that align with their interests. 

- TravelRate will make it easier to create and customize travel routes.

- Disinformation about destinations and activities: Users need accurate and up-to-date information about cities and attractions. TravelRate will provide complete and up-to-date data for better decision making.

## Special packaging instructions

- The software must be packaged as a secure web application, with HTTPS protection.

- Compliance with laws: Consider data privacy regulations (such as GDPR).

- Export user data, reviews and travel routes in standard formats (e.g. JSON, CSV).

# 3. Specific requirements
## 3.1 External interfaces
| Name of item        | City information                                                         | City rankings                                                     | Route creation                                                   | City recommendation                                                |
|---------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------------------------------------|-------------------------------------------------------------------|
| **Description of purpose** | Collect and update relevant city data to keep the database current and accurate | Provide users with detailed and ranking information about cities   | Provide users with tools for route creation                      | Collect and analyze user data to understand their travel preferences using AI to provide personalized recommendations |
| **Source of input or destination of output** | External APIs and databases providing city data                      | User interface where rankings are displayed                        | Users enter cities to travel routes and user interface where travel routes are displayed | User-entered information, search history                           |
| **Valid range, accuracy, and/or tolerance** | Data must be accurate and up-to-date                                 | The information provided should reflect up-to-date data with accuracy | n/a                                                              | Entries should be congruent with user interests                    |
| **Units of measure**   | Demographic, weather and other data                                      | City rankings with scores from 1 to 10                              | n/a                                                              | User preferences and tastes                                        |
| **Timing**            | City information must be constantly updated                              | The outputs should be generated immediately upon user request, with response times within seconds | Entry of cities to the route should be immediate               | Recommendations should be generated quickly after a recommendation is requested |
| **Relationships to other inputs/outputs** | Link to user’s ratings and personalized recommendations              | The information displayed to the user depends on the related input data | Information displayed to the user should be consistent with the information in rankings | Recommendations generated are related to the input data and patterns detected by the AI |
| **Screen formats/organization** | Travel routes with the different cities                               | Screen is showing rankings in an organized and easy to understand way | Screen displays routes in an organized way                      | Organized screens displaying city recommendations in a visually appealing format |
| **Window formats/organization** | n/a                                                                        | n/a                                                               | Organized windows that allow the user to view route information  | User preferences and data in structured formats, e.g., JSON, relational databases |
| **Data formats**       | Structured data in JSON or XML to be imported into the database         | Output in HTML or JSON format for display on the web                | Output in HTML or JSON format for viewing on the web             | n/a                                                               |
| **Command formats**    | Commands to search, filter, and modify data within the site             | The site responses to requested commands like filters               | Commands for searching, filtering, and modifying data within travel routes | Commands to adjust preferences, request new recommendations, and update user data |
| **End messages**       | n/a                                                                      | Confirmation messages to the user when an action has been completed, e.g., “City scored successfully” | Confirmation messages to the user when an action has been completed, e.g., “Route saved successfully” | Messages to the user indicating that recommendations have been successfully generated, e.g., “Here are your personalized travel recommendations” |


## 3.2 Functions
| UID  | Requirement Description                                                                                                                                            |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FR01 | If the user wants to see the ranking of the top 250 cities then the web app must provide the user with the ability to rank from 1 to 10 the cities to constantly adjust the ranking. |
| FR02 | If the user wants to rate a city the web app must provide the user the ability to write the reviews using different characteristics.                                 |
| FR03 | If a user wants to respond to other user’s ratings the web app could allow the user to complement or help the other users by sharing their own experience or comments. |
| FR04 | If the user wants to browse the site without registering the web app should allow browsing as a guest without the need of an account if the user does not wish to access additional functionalities. |
| FR05 | If security needs to be improved the authentication system could implement to ensure data privacy and security ensuring no password leakage.                         |
| FR06 | If the user wants to create a travel route the web app must provide tools for route planning and customization.                                                     |
| FR07 | If the user wants to save a travel route the web app should allow the user to save own routes or routes created by other users.                                     |
| FR08 | If artificial intelligence is used for recommendations the web app must suggest new cities based on user preferences.                                              |
| FR09 | If the user wants to search for cities the web app must provide search filters by criteria to cities such as continent, size, rating, among others.                 |
| FR10 | If the user wants to access detailed information about a city the web app must query the database to display details and relevant updated data.                     |
| FR11 | When the information of a city is updated in the database the notification system could notify users interested in that city to keep the users informed of changes or news. |
| FR12 | If the user needs to browse the page the web app must provide an efficient search bar that facilitates navigation throughout the page and takes no more than 5 seconds to return results. |
| FR13 | If the user wants to access the site the web app should show a clear and accessible main menu.                                                                     |
| FR14 | When the user wants to see the "City of the day" the web app won’t use artificial intelligence to recommend a city based on important event in the place.           |
| FR15 | If the user wants to see specific rankings the web app should offer more detailed rankings, such as the top 50 by continent using the same ranking system.          |
| FR16 | If the user wants to modify a travel route the web app should provide an option to add or remove cities from planned routes.                                        |


## 3.3 Usability requirements
- **WHEN** navigating the platform, it **SHOULD BE** intuitive and simple, with a logical structure consistent with current platform models.
- **DURING USE** of the website, the design **SHALL MINIMIZE** the occurrence of errors by users through the clarity of city and route search instructions.
- **WHILE** browsing the website, the response time of the system to the user's actions **MUST BE** fast and satisfactory, avoiding long waiting times for loading.
- **WHEN** performing a search for city or route information, the system **SHOULD PROVIDE** accurate and relevant results based on the user's input.
- **AFTER** using the platform for navigation and search, users **SHOULD FEEL** satisfied with their experience.
## 3.4 Performance requirements
- The TravelRator system **SHALL RESPOND** to user login requests **WITHIN 3 seconds**.
- The profile pages in TravelRator will have a loading time of **2 seconds on average** across different devices and browsers.
- The Travel Rate system **MUST SUPPORT** a minimum of **300 online users**.
- The TravelRator system **SHALL HANDLE** a minimum of **1,000 search queries PER MINUTE** without performance degradation.
- The TravelRator system **SHALL PROCESS** user data updates (e.g., profile edits) **WITHIN 2 seconds** of submission.
## 3.5 Logical database requirements
- The TravelRator system **SHALL RESPOND** to user login requests **WITHIN 3 seconds**.
- The profile pages in TravelRator will have a loading time of **2 seconds on average** across different devices and browsers.
- The Travel Rate system **MUST SUPPORT** a minimum of **300 online users**.
- The TravelRator system **SHALL HANDLE** a minimum of **1,000 search queries PER MINUTE** without performance degradation.
- The TravelRator system **SHALL PROCESS** user data updates (e.g., profile edits) **WITHIN 2 seconds** of submission.
## 3.6 Design Constraints

### Regulatory Compliance

#### Data Privacy and Security
- The system must comply with the General Data Protection Regulation (GDPR) and other relevant data protection laws.
- This imposes constraints on how user data is collected, stored, processed, and shared.
- All user data must be encrypted during storage and transmission, and users must have the ability to manage their data (e.g., request deletion or access).

### Technology Stack

#### Legacy Integration
- The system must integrate with existing legacy systems, including databases and third-party APIs that are already in use within the organization.
- This may limit the choice of new technologies or frameworks that can be adopted.

#### Frontend and Backend
- The frontend must be developed using HTML and CSS, and the backend must utilize Django.
- This constrains the selection of tools and frameworks that can be used in the project, as well as the programming languages.

### Performance Constraints

#### System Load
- The system must support a minimum of 300 concurrent users and handle a minimum of 1,000 search queries per minute without performance degradation.
- This imposes constraints on the system architecture, requiring careful design of load balancing, database queries, and caching mechanisms.

#### Response Time
- The system must ensure that user login requests are processed within 3 seconds, and profile pages load within 2 seconds.
- This necessitates optimization at both the server and client sides, as well as efficient database management.

### User Experience

#### Cross-Browser Compatibility
- The system must be compatible with major web browsers (e.g., Chrome, Firefox, Safari, Edge) on both desktop and mobile platforms.
- This restricts the use of certain cutting-edge features that may not be uniformly supported across all browsers.

#### Accessibility
- The system must meet accessibility standards such as WCAG 2.1, ensuring that it is usable by people with disabilities.
- This requires the inclusion of features like screen reader support, keyboard navigation, and appropriate color contrasts, which may limit design choices.

### Security Constraints

#### Secure Communication
- All data exchanged between the client and server must be secured using HTTPS.
- This imposes a constraint on the system design, requiring the use of SSL/TLS certificates and secure coding practices to prevent vulnerabilities like cross-site scripting (XSS) and SQL injection.

#### Authentication and Authorization
- The system must include a robust authentication and authorization mechanism to protect user accounts and data.
- This necessitates the use of secure password storage techniques (e.g., hashing), multi-factor authentication, and role-based access control (RBAC).

### Data Management

#### Data Storage
- User data, including profiles, travel history, and saved routes, must be stored in an online repository that is both secure and scalable.
- The choice of database technology must support high availability and redundancy, which may limit the options for database management systems.

#### Data Export
- The system must allow users to export their data (e.g., reviews, travel routes) in standard formats such as JSON or CSV.
- This imposes constraints on how data is structured and stored within the system.

### Internationalization and Localization

#### Multilingual Support
- The system must support multiple languages to cater to a global audience.
- This constraint affects the design of the user interface, content management, and possibly the database schema to accommodate text in various languages.

### Project Limitations

#### Budget and Resources
- The project has a limited budget and resource allocation, which constrains the scope of features that can be implemented.
- This requires prioritization of essential features and possibly the use of open-source tools to minimize costs.

#### Development Timeline
- The system must be developed within a specific timeline, which limits the time available for research, development, testing, and deployment.
- This may lead to the need for compromises in the selection of tools, technologies, or feature sets.

# 4. Video
- [Click Here](https://www.youtube.com/watch?v=TwGQvWhHWNY)

# 5. Project management
- Weekly meetings
   1. [Weekly 1: 2024-07-24](Weekly1.md)
   2. [Weekly 2: 2024-07-24](Weekly2.md)
- See backlog [here](https://github.com/users/juanda151005/projects/3)