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
The purpose of the TravelRate: Your Global Travel Guide software is to offer a comprehensive platform for travelers looking for diverse opinions on cities and tourist attractions. This website will allow users to explore their preferred travel destinations, access a list of the 250 most rated cities by travelers around the world, and create and save their own personalized travel routes. TravelRate also aims to collect and present opinions from a wide variety of travelers, facilitating a more efficient and comprehensive search for the ideal destination, saving time and effort in the travel planning process.
## 1.2 Scope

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
### User Interface

### Data Interface

### Communication Interface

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

## 3.4 Performance requirements

## 3.5 Logical database requirements

## 3.6 Design constraints

# 4. Video

# 5. Project management
