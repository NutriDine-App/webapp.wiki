Customer Discovery was done in Several Stages

## Usability Testing & User Interviews
With the completion of our Beta application, we sought feedback from our target market. To accomplish this, we conducted usability tests, followed by conversations regarding the product that were led by the users. We began the usability test by providing a very brief introduction to NutriDine. Users were told the purpose of the app is to bring accurate nutritional information to a centralized location from hundreds of take-out and/or dine-in restaurants. From here, we silently observed the users as they created accounts and navigated the various features. We paid close attention to user emotions, product engagement, and their general demeanour. When the users felt they had sufficiently explored the app, we followed up with user-led informal conversations. The users discussed their experiences, explained their pain points, and discussed any unnecessary or missing features. Based on the 3 experiments conducted, we made the following conclusions.

### Interviewees
The first interview closely matched our [Samuel](https://github.com/SENG480a-NutriDine/webapp/wiki/Personas) persona. They are a male 30 year old avid mountain biker. They are financially comfortable, and actively work towards improving their fitness through deliberate exercise and nutrition. 

The second interviewee most cloesly matches our [Sandra](https://github.com/SENG480a-NutriDine/webapp/wiki/Personas) persona. They are approximately 65 years old, male, and always on the move. This interviewee is not very tech literate, and has high blood pressure. They have been told to limit their processed/packaged foods to limit sodium consumption.

The third interviewee most closely matches the Jackson [persona](https://github.com/SENG480a-NutriDine/webapp/wiki/Personas). They are 28 yeras old, female, and a type I diabetic. As a result, they are very mindful of their sugar consumption. 

### Usability Testing Conclusions
**1.** What are classified as _High Protein_, _Low Calorie_ & _Low Fat_? It would be nice to be able to edit these values, but at the very least the user would like to know what the threshold is. They would also like to see more _Food Type_ options.

<img width="250" alt="image" src="https://github.com/SENG480a-NutriDine/webapp/assets/76227136/d560d7e4-a9c5-4f3d-b3e2-c89d00b0b425">

**2.** Select users noticed there were missing food items from the meals displayed on the Restaurant Page (this is actually a fundamental limit with the free plan of NutritionIX - the endpoint we have access to will only return 20 results, and the legitimate version of this app would not suffer from this problem.)

**3.** Users were confused by the `Âµg` (microgram) symbol in the micronutrient Watch List.

<img width="250" alt="image" src="https://github.com/SENG480a-NutriDine/webapp/assets/76227136/1792a948-061f-4eb6-8b66-922e22625df2">

**4.** Thought the name of the app is bland. It states what the app is, but felt like "reading a description" of the product. The user recommended using something a little more catchy. Ideally one, maximum of two syllables.

**5.** Likes the clean structure of the website, but thinks the colours are bland and could use more "pop!"

**6.** When you click on a meal, why do they all have the same photo underneath the nutrition label? (According to the NutritionIX API, this is supposed to be a photo of the meal. It does appear that very few meal items include a photo, so the user has been seeing the fallback image. This might be worth removing.)

**7.** "I really like being able to filter by macronutrients, but it feels like I should also be able to filter based on my Watch List Items and there's no option to do so? I think you should also be able to filter by common criteria like gluten free, vegetarian...etc."

## Booster Juice Out-Reach
We wanted to gauge a very rough idea of how many people care about the consumption of their macronutrients. To do this, we went to the Hillside Mall Booster Juice and posed a simple question to the employees. "As a percentage, how many customers do you think add protein to their smoothies?" The beautiful thing about this question is that Booster Juice upcharges the customer $2 for protein powder, which is essentially asking, _Would you pay an extra $2 to increase your protein macronutrient?_ On average, the employees reported roughly half of the customers requested the protein boost. This was a clear sign that here in Victoria, there is a significant amount of people who care about their macronutrients, even if 50% is a gross overestimation. 

## Reddit Out-Reach
We made the same post on two subreddits; r/nutrition and r/macros. The former is a massive community of 4.1 million members, while the latter is much smaller at 4.1 thousand members. This served as a sanity test to validate whether or not people experience a problem finding nutritional information when eating out.


## Survey
The following interview questions were created and then answered by 9 people. 

[Questionnaire & Responses - Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSfI--D-4eOGp82mIaO9Lm1XP1gFww-FAqDUXJeQwA8iADj09Q/viewform?usp=sf_link) 

_Note: Teaching staff many not be able to see the responses. If that occurs, we have linked the google form responses to a sheet you may view [here.](https://docs.google.com/spreadsheets/d/15a6pokRRVbXgDMSTJRxifa4A1X9sEHyO0Vy9lKgvQxY/edit#gid=145680153)_

[Questionnaire Draft - Google Docs](https://docs.google.com/document/d/15QJtckKQONdAWStSGB3msKxu0ijxhp1E3JFuLv1cttQ/edit#heading=h.lyh6e5u2qnbs)



#### r/nutrition
<img width="278" alt="image" src="https://github.com/SENG480a-NutriDine/webapp/assets/76227136/3c0c4732-bc7a-4f1d-b62e-79b98c151ae6">
<img width="280" alt="image" src="https://github.com/SENG480a-NutriDine/webapp/assets/76227136/87029df7-826b-4679-91cb-5bc5d445e725">

 #### r/macros
<img width="278" alt="image" src="https://github.com/SENG480a-NutriDine/webapp/assets/76227136/74284cfe-1808-40c1-a8ec-1d1cef9eaaf8">
<img width="277" alt="image" src="https://github.com/SENG480a-NutriDine/webapp/assets/76227136/d727f1a3-6982-4c78-8b69-fb194280ffb3">


## Wellness Industry Findings
There is a significant number of YouTube videos with millions of views focused on selecting from chain restaurants based on their nutritional information. Some of these videos:
1. **Healthy Fast Food Meal Choices!:** https://youtu.be/6FQnXFi7l3Q?si=5kc8WoTh_g1UN_J_
2. **Best Fast Food Options:** https://youtu.be/bB2qYytNOWU?si=ywFMDAGgGirAcD37
3. **Healthy Fast Food Meal Options:** https://youtu.be/lQ0F-nAckHg?si=-MXqId4gxG5ksOOo
4. **Healthy Fast Food Meal Choices:** https://youtu.be/ZadtlnJh6wg?si=PM1Q-IHLp-30k11x

There are also papers on post-pandemic nutritional trends and based on research done by nutritional scientists at Vienna University, NutriDine aids user with at least three of the top ten nutritional trends of 2024:
[1] N. Banov, “The top 10 nutrition trends of 2024:  moonshot pirates blog,” Moonshot Pirates, https://moonshotpirates.com/blog/the-top-10-nutrition-trends-of-2024/ (accessed Mar. 8, 2024). 

## Early-Stage Business Analysis
A comprehensive market evaluation was completed. This document explores market needs, trends and threats, and a close examination of major competitors. It also examines the position NutriDine fits in through a SWOT analysis, market strategy, financial model and recommendation.

The findings in this document were very influential in redirecting NutriDine's vision towards an informed-eating, subscription-based application. 

[Business Analysis Document](https://docs.google.com/document/d/16ysP3wYAKE43qi0PuyIM_epd01ZRykpKJ3UZRl21PNU/edit?usp=sharing )
