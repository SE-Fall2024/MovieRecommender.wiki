## Welcome to the _**MovieMatch **_Wiki!

Our system suggests movies tailored to a user’s preferences by analyzing their previously liked movies and factoring in movies that similar users have enjoyed. This approach ensures each recommendation aligns closely with the user’s unique taste.

**Recommendation Approaches**

* Content-Based Filtering
* Collaborative Filtering
* Item-Item Collaborative Filtering
* User-User Collaborative Filtering

Our approach to building a recommendation system focuses on two primary methodologies: Content-Based and Collaborative Filtering. Content-Based filtering generates recommendations by examining only the user’s personal viewing history, suggesting movies from genres they have previously enjoyed. This method is effective for providing relevant suggestions based purely on individual preferences. 

In this project, however, we have implemented Collaborative Filtering (CF), a more dynamic approach that leverages information from multiple users. Collaborative Filtering in our system is divided into two types: Item-Item Collaborative Filtering and User-User Collaborative Filtering. With Item-Item CF, the system recommends movies that are similar to those the user has already liked. User-User CF, on the other hand, identifies users with similar tastes and recommends movies based on the preferences of those like-minded users. This blend of approaches allows us to create a more socially aware recommendation experience.

The recommend(userID) function is a key component of our system’s recommendation engine. This function takes a user ID as input and, depending on the collaborative filtering type, either identifies similar items (in the case of Item-Item CF) or finds users with overlapping tastes (in the case of User-User CF). By combining these insights, the function provides the most relevant movie suggestions for each user.

To illustrate our approach, let’s look at some practical use cases. In a Content-Based Filtering scenario, if Lisa’s favorite genre is horror and she has watched movies like Annabelle and The Conjuring, our system would suggest similar horror titles such as IT, Us, and Get Out, aligning with her established preferences. In an Item-Item Collaborative Filtering example, suppose Romeo has watched Seven and Shutter Island and rated them both 5/5. The system would then analyze other highly rated movies within similar genres and themes and recommend The Prestige and Inception to Romeo, enhancing his experience with suggestions in line with his past likes. Finally, in a User-User Collaborative Filtering scenario, if Romeo has given Avengers: Infinity War a 5-star rating, the system might find that Juliet, who also rated Infinity War highly, has rated Avengers: Endgame with a 5 as well. Based on this shared preference, the system would recommend Avengers: Endgame to Romeo, recognizing the overlap in taste between the two users.

Through this combined approach, our system is able to provide tailored, dynamic movie recommendations by understanding individual preferences and drawing meaningful connections with similar users. This results in a highly personalized and enjoyable viewing experience for each user.