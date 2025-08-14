# Website Inspirations
Below are websites we pulled inspiration from when designing the website:
* [Super Mario](https://mario.nintendo.com/) 
* [Mario Kart 8 Deluxe – Booster Course Pass](https://mariokart8.nintendo.com/booster-course-pass/) 
* [Mario Kart Tour](https://mariokarttour.com/en-US)
* [ELDEN RING](https://eldenring.bn-ent.net/en/) 
* [Patch Notes](https://www.leagueoflegends.com/en-us/news/tags/patch-notes/)


## Mariokart 8 Website
Notes:

<img width="512" height="254" alt="image" src="https://github.com/user-attachments/assets/3b36914b-7d37-4e95-bcb1-b6a23692b21b" />

* Really cool automatic carousel displaying the concepts of different tracks on the first page. Helps the user get the sense of different tracks and
the general vibe of the game.  
* Has a button at the top to reduce animations.  This is a very nice feature to have for this particular website as there are a lot of animations that could potentially overwhelm the user.
* The website keeps all of its content on one page.  Content includes tracks, characters, and features that separate this game from previous Mario Kart games.
* The website uses aesthetic theming very similar to the actual game.  For example the character section is organized in a similar manner to the character select in game.


## Super Mario Website
Notes:

<img width="512" height="254" alt="image" src="https://github.com/user-attachments/assets/9c2e3acf-acd1-46c4-9194-ff45b064d312" />

* Has a carousel for characters.  If you click on one of the characters there is a pop out with more information about the character.  Information about the characters provides a brief introduction to them.  Each pop out is also personalized to the character and uses their primary color and symbol.


## League of Legends Patch Notes
Notes:

<img width="512" height="254" alt="image" src="https://github.com/user-attachments/assets/8699e41e-0ed2-419c-9dc4-f05a1157e4f7" />

* Patch notes are organized in a grid pattern, with each Patch note including a piece of art from the game connecting to the update, the date it was released, and a short sentence telling players to check out the update.

<img width="254" height="512" alt="image" src="https://github.com/user-attachments/assets/78db51ea-1658-400a-a551-124ce1322834" />

* When you click on a patch note, it opens up into a new page that contains more information of what the update includes.  The image, date, and text from the card on the previous page are also included at the top of the full page version.
* The text in the patch notes is also geared towards it's target audience of League of Legends players.  It's informal, fun, and aiming to hype players for the updates and fixes, while still being informative.

# Tech Stack
We compared several front-end options: React, Next.js, Angular, and Vue, along with styling choices (plain CSS vs. Tailwind CSS) and UI libraries (shadcn, Radix UI, Chakra UI). Based on team familiarity and our need to build a single-page app with reusable components, we chose React as the core UI tool. We decided to style with Tailwind CSS to move faster and because libraries like shadcn are built for Tailwind and are easy to customize. We also compared React to Next.js: React is simpler and great for SPAs, while Next.js adds built-in routing and server/static rendering for better defaults and larger, more structured apps. For now, React meets our scope; if we later need SEO (Search Engine Optimization), SSR (Server SIde Rendering), or a stronger app structure, we can adopt Next.js without changing our component approach. Our UI stack will start with shadcn for modern, accessible components, using Radix UI or Chakra UI as needed. During the project, we also discovered Aceternity and began using it as an additional UI component library to speed up component creation timelines.