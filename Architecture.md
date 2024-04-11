The NutriDine `webapp` repo is a frontend application that interacts with two backends. The first, is the NutritionIX API that provides information on meals. We are using the `search/instant` and the `search/item` end points. The second database is Firebase, which is used for user authentication, and storing all user preferences. This database is directly managed within the FireBase console.

![image](https://github.com/SENG480a-NutriDine/webapp/assets/76227136/dbf99c9e-1f96-4725-b6e3-fba90f393cdc)

- Frontend application is hosted on Netlify.
- [Hacker Plan](https://www.nutritionix.com/business/api) is used to integrate with NutritionIX.
- Firebase authentication services are used (not directly stored in the firestore database).
- Firebase firestore database is used for storing uyser preferences.
