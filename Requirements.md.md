# Functional Requirements

## MoSCoW Method

The requirements are categorized using the MoSCoW method:

- **M** - Must have: Critical requirements for the system.
- **S** - Should have: Important but not critical requirements.
- **C** - Could have: Desirable requirements but not necessary.
- **W** - Won't have: Requirements that are out of scope.

## Full Requirements List

Below is the full list of requirements derived from the template.

### Table of Requirements

| UID  | Conditions under which a behavior occurs                           | Family of systems, subsystems, or parts of a system | The degree of priority | The activity                                           | The object or objects                    | Conditionality in the object | The complementary details                                   | Verification criterion of the requirement               |
|------|--------------------------------------------------------------------|-----------------------------------------------------|-----------------------|-------------------------------------------------------|-----------------------------------------|------------------------------|------------------------------------------------------------|----------------------------------------------------------|
| FR01 | If the user wants to see the ranking of the top 250 cities          | the web app                                          | must                  | provide the user with the ability to rank from 1 to 10 | the cities                              | -                            | to constantly adjust the ranking                            | -                                                        |
| FR02 | If the user wants to rate a city                                    | the web app                                          | must                  | provide the user the ability to write                 | the reviews                             | -                            | using different characteristics                            | -                                                        |
| FR03 | If a user wants to respond to other user’s ratings                  | the web app                                          | could                 | allow the user to complement or help                  | the other users                         | -                            | by sharing their own experience or comments                | -                                                        |
| FR04 | If the user wants to browse the site without registering            | the web app                                          | should                | support                                              | guest browsing                          | if the user does not wish to access additional functionalities | -                                                        |
| FR05 | If security needs to be improved                                    | the authentication system                            | could                 | implement                                           | a user information protection system    | -                            | to ensure data privacy and security                        | ensuring no password leakage                              |
| FR06 | If the user wants to create a travel route                          | the web app                                          | must                  | provide tools for                                    | route         | -                            | planning and customization                                                          | -                                                        |
| FR07 | If the user wants to save a travel route                            | the web app                                          | should                | allow the user to save own                              | routes  | -                            | or routes created by other users                                                          | -                                                        |
| FR08 | If artificial intelligence is used for recommendations              | the web app                                          | must                  | suggest                                             | new cities                              | -                            | based on user preferences                                  | -                                                        |
| FR09 | If the user wants to search for cities                              | the web app                                          | must                  | provide search filters by criteria                   | cities                                  | -                            | such as continent, size, rating, among others              | -                                                        |
| FR10 | If the user wants to access detailed information about a city       | the web app                                          | could                 | query                                               | the database                            | -                            | to display details and relevant updated data               | -                                                        |
| FR11 | When the information of a city is updated in the database           | the notification system                              | could                 | notify                                              | users interested in that city           | -                            | to keep the users informed of changes or news              | -                                                        |
| FR12 | If the user needs to browse the page                                | the web app                                          | must                  | provide an efficient                                 | search bar                              | -                            | that facilitates navigation throughout the page takes             | no more than 5 seconds to return results            |
| FR13 | If the user wants to access the site                                | the web app                                          | should                | show a clear and accessible                          | main menu                               | -                            | -                                                          | -                                                        |
| FR14 | When the user wants to see the "City of the day"                    | the web app                                          | won't                 | use artificial intelligence to recommend             | a city                                  | -                            | based on important event in the place                      | -                                                        |
| FR15 | If the user wants to see specific rankings                          | the web app                                          | should                | offer more detailed rankings                         | such as the top 50 by continent         | -                            | using the same ranking system                              | -                                                        |
| FR16 | If the user wants to modify a travel route                          | the web app                                          | should                | provide an option to add or remove                                 | cities                    | -                            | from planned routes                                         | -                                                        |

### Complete Requirements List

1. **(FR01)** If the user wants to see the ranking of the top 250 cities then the web app must provide the user with the ability to rank from 1 to 10 the cities to constantly adjust the ranking.
2. **(FR02)** If the user wants to rate a city the web app must provide the user the ability to write the reviews using different characteristics.
3. **(FR03)** If a user wants to respond to other user´s ratings the web app could allow the user to complement or help the other users by sharing their own experience or comments.
4. **(FR04)** If the user wants to browse the site without registering the web app should allow browsing as a guest without the need of an account if the user does not wish to access additional functionalities.
5. **(FR05)** If security needs to be improved the authentication system could implement to ensure data privacy and security ensuring no password leakage.
6. **(FR06)** If the user wants to create a travel route the web app must provide tools for route planning and customization.
7. **(FR07)** If the user wants to save a travel route the web app should allow the user to save own routes or routes created by other users.
8. **(FR08)** If artificial intelligence is used for recommendations the web app must suggest new cities based on user preferences.
9. **(FR09)** If the user wants to search for cities the web app must provide search filters by criteria to cities such as continent, size, rating, among others.
10. **(FR10)** If the user wants to access detailed information about a city the web app must query the database to display details and relevant updated data.
11. **(FR11)** When the information of a city is updated in the database the notification system could notify users interested in that city to keep the users informed of changes or news.
12. **(FR12)** If the user needs to browse the page the web app must provide an efficient search bar that facilitates navigation throughout the page and takes no more than 5 second to return results.
13. **(FR13)** If the user wants to access the site the web app should show a clear and accessible main menu.
14. **(FR14)** When the user wants to see the "City of the day" the web app won’t use artificial intelligence to recommend a city based on important event in the place.
15. **(FR15)** If the user wants to see specific rankings the web app should offer more detailed rankings, such as the top 50 by continent using the same ranking system.
16. **(FR16)** If the user wants to modify a travel route the web app should provide an option to add or remove cities from planned routes.
