Throughout this course, NutriDine has undergone several critical pivots as we work towards solving our user's core problem, informed eating. This page is dedicated to the journey, as well as the projection of the product. Each milestone displays the ideation, current and planned work at each stage of the course.

**To view the detailed Feature List with corresponding deadlines, please visit the [Feature List Project here.](https://github.com/orgs/SENG480a-NutriDine/projects/2)**

 
# Project Proposal (Jan 26, 2024)
### Vision
NutriDine was formed based on a simple problem. There is a lack of macronutrient information when ordering food. 
The vision at this stage was to create an Uber Eats-style app focusing on clear macronutrient information, allowing users to find meals based on their dietary needs. 

### Key Details
- Required both customer and restaurant participation.
- NutriDine would have its own database that stored detailed nutritional information on meals that were available to order
- A mobile application that allowed users to filter by macronutrients, and place an order on NutriDine.

### Work Completed
- Many brainstorming sessions, idea refinement and problem formation
- Early-stage customer discovery
- Presentation

### Monetization Methods
- Taking a percentage from each transaction.

### Problems
- Required users to get restaurants to opt-in
- Required restaurants to get users to opt-in
- A competitive market with low margins
- Very successful competitors that could easily implement a similar feature



# Milestone #1 (Feb 16, 2024)
### Description 
Recognizing the major pitfalls, we decided to pivot away from a 2-sided business model and focus on the user. The main problem we aim to solve is as such: there is no convenient way to order food based on the macronutrients of the meal. We aimed to create an excellent database and search engine that allows people to order take-out meals based on the macronutrients that meet their goals. Once the user finds the meal they would like to order, we redirect them to the location where they can place the order. 

### Key Details
- A mobile application that allows users to conveniently order take-out meals based on their macronutrient meals
- The app does not handle payment, it redirects users to the current location to order food. 
- In-house database with macronutrient information to pull from

### Work Completed
- React Native application that was functional on iOS, Android & Web
- Created a Firebase backend, and an admin-facing form for data-entry 
- Google authentication and sign-in

### Monetization Methods:
- Ad-based revenue model

### Problems
- Lack of customer discovery, varying visions between team members
- The number of required users to make the business model profitable was very optimistic
- Scraping this data would be very difficult/impossible at the scale required to become profitable
- React Native was more foreign than expected, and emulator/simulator problems were rapidly slowing progress.
  - We ultimately deprecated this repository in favour of adopting a ReactJS stack, [repository found here](https://github.com/SENG480a-NutriDine/webapp). The original [mobile repository](https://github.com/SENG480a-NutriDine/mobile) can be found here.



# Milestone #2 (Mar 8, 2024)
### Vision
This milestone was focused on user discovery, business model development and research. Our key finding was that the wellness industry is thriving, and profitable, and there are more people than ever interested in informed eating. This newfound understanding redirected our focus from macronutrient-based food ordering to providing an informed eating service. To accomplish this, we decided to power our app with NutritionIX - the largest verified nutrition database, to create a paid subscription app that easily allows users to find extensive nutritional information about meals they are ordering, or consuming at a restaurant.

### Key Details
- Powered by the largest verified nutrition database, covering nearly 900 restaurants in Canada and the U.S, as well as hundreds of thousands of common food items
- Create a subscription-based app that..
  - Creates convenient access to nutritional facts when ordering food at hundreds of sit-down and take-out restaurants
  - Informs users where they can order take-out from, and redirects
  - Allows users to find meals based on their macronutrient needs
  - View meals with nutritional information based on the specific restaurant, or based on a custom food query

### Work Completed
- Custom discovery
  - Surveys
  - Reddit Posts
  - Interviews
- Created a new web-based application that supports
  - Searching for a meal based on macronutrients (full integration with NutritionIX)
  - Detailed nutritional information for food

### Future Work Planned
- Create quick filters (search by common food items like sushi, salad.. etc)
- Create a restaurant page so users can view all food items offered at any restaurant (for example: see the complete nutritional information for all menu items at The Keg)
- Subscription-based entry (only paying customers can use the app)
- Create user profiles
  - Therefore, the detailed nutritional daily values are personalized to your size and activity level


### Monetization Methods:
- Monthly/Annual subscription. Small $1-3/month early-adoptor pricing.



# Milestone #3 (Apr 5, 2024)
### Vision
The primary objective for milestone three was app development and usability testing. Having completed a thorough round of customer discovery and landing on a promising financial model, we set our sights on rapidly developing the application, then getting it in front of our target audience for feedback. 

### Key Details
- Created a new Backend for authentication and storing user preferences
- Completed the Public Beta version of the app.
- Ran Usability Tests.

### Work Completed
- Create a login & registration procedure. This includes manual sign-up, Google auth, Twitter auth, GitHub auth and password recovery (via an email reset).
- Create a user profile page that allows users to customize their nutritional labels. This process involved creating a new database (second to NutritionIX) to store preferences.
- Created a Browsing Page, where users can search for meals via popular filters or custom queries.
- Created a Restaurants Page, where users can search for specific restaurants, then via all of the menu items available for nutritional information comparison.
- Ran **XXX** Usability Tests on the Beta version of the app. We silently observed user behaviour, followed by user-led conversations about their pain points, favourite features, requests, and anything else they wanted to mention to direct our future work.

### Future Work Planned
- Meal Comparison Feature
  - When dining in at a restaurant, it's difficult to compare menu items when the user can only have one nutritional label open at a time. 
- Add more Browse Page Filters & allow users to customize the quick-select labels _high-protein, low-calories & low-fat_.

### Problems
- Team members had many conflicting class deadlines/priorities that resulted in missing our internal deadline for the beta release version. This reduced the amount of usability testing conducted, therefore making is less valuable than anticipated.

# Final Submission (Apr 11, 2024)
### Goal
Our goal for the final submission was to resolve all small bugs, update the documentation, and overall leave the project in a well-organized, functional and coherent state.

### Work Completed
- Deleted the old mobile repository wiki and updated the README.
- Planned the next set of project features and updated our backlog of tickets.
- Fixed many small bugs / UI papercuts based on customer discovery.

# Beyond The Course
The goal of NutriDine is to become a paid subscription application that creates a personalized environment to help users make informed dining decisions. We have broken down the remaining work as such:

### Before Going to Market
- [Complete the Usability Testing](https://github.com/orgs/SENG480a-NutriDine/projects/2/views/1?pane=issue&itemId=59472709)
- [Rebrand the Company Name](https://github.com/SENG480a-NutriDine/mobile/issues/63)
- [Gain full NutritionIX Access](https://github.com/orgs/SENG480a-NutriDine/projects/2/views/1?pane=issue&itemId=59471728)
- [Make the UI More Appealing](https://github.com/orgs/SENG480a-NutriDine/projects/2/views/1?pane=issue&itemId=59353273)

### Top Priority After Going to Market
- [Allow User to Customize Home Page Filter](https://github.com/orgs/SENG480a-NutriDine/projects/2/views/1?pane=issue&itemId=59352659)
- [Allow Micronutrient Filtration](https://github.com/orgs/SENG480a-NutriDine/projects/2/views/1?pane=issue&itemId=59353562)