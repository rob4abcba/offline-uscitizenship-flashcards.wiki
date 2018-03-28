Welcome to the offline-uscitizenship-flashcards wiki!
I, rob4abcba, cloned the project offline-uscitizenship-flashcards from tanyagupta.
I hope to either contribute to her project or create my own Mandarin Chinese flashcards based off her US citizenship flashcards as a starting point.
About this app 
tanyagupta edited this page 3 days ago · 5 revisions
 Pages 6
Home
About this app
How to contribute
How to get started with open source
How to run the app
Lighthouse scores for this app
Clone this wiki locally

https://github.com/tanyagupta/offline-uscitizenship-flashcards.wiki.git
Background
This app was built as part of coursework for Udacity's Grow with Google Scholarship gwg

Technologies used
Backend
The backend from where information such as capitals, questions etc are derived is a sheets file, which is serving JSON data

Progressive Web App
This is a progressive web app that is storing data about questions, answers, politicians, and capital and caching all relevant files

Indexeddb
There is one database with three object stores:

politicians
questions
capitals There are idb methods written to store and access data
Service Workers
A service worker has been created and is running in the background when the app starts

Cache API
The Cache API is storing assets such as:

Fonts
404 and a "not cached" page
Libraries
Script file
Manifest.json
The Cache api is used to delete unused caches

Languages/Libraries/Frameworks
Javascript
jQuery
HTML/CSS
Hosting
Hosted on Github pages
