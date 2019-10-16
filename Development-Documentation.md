The idea of this document is to provide detailed discussion and documentation on the relevant technologies and services that will be used in the project. This includes a description of what the technology is, the benefits of using over similar technologies, the risks or costs involved, why this tech used for this project. This document will allow other students the ability to further develop this project.

### Document References
- **Requirements Analysis Document** - Describes what the project is seeking to achieve, including requirements and considerations for those requirements.
- **Skills and Resource Audit** - Provides the skills and tools that are needed to carry out the project. This includes links to documentation and useful information.
- **Risk Register** - A discussion of possible risks to the project.
- **Project Acceptance Test** - A document listing the test cases for the project that will determine the progress of the project.
- **A set of stories** - A set of high-level scenarios that will determine the success of the project.
- **Admin documentation** - Instructions for the admins for adding/editing/deleting pois for the UWAHS members/volunteers
- **Features list** - A list of features and ideas for the future development of the project


### Firebase - https://firebase.google.com/
A back-end service backed by Google that manages infrastructure and hosts mobile and web apps. It supports iOS, Android and websites. It comes with easy to understand documentation and a large range of video tutorials. It comes with many Google services such as database management, authentication, cloud storage and more. Deploying an app on Firebase will automatically deploy using an SSL certificate which gives it HTTPS support. This will be needed for a location-based app. Firebase provides user-friendly back-end management and generous free tier and pricing. It provides easy scaling when there is an increased number of users.
Firestore is being looked at for users reading data from the database. Media such as images and audio files will be queried using Firestore so all the data isn’t stored on the user’s phone. This data will also be frequently accessed so using Firestore may be a better choice than Firebase realtime database. For info about that here: [Cloud Firestore](https://firebase.googleblog.com/2017/10/cloud-firestore-for-rtdb-developers.html). Firebase services used:
* Hosting - to host the website so it is available to the public
* Firestore - for database storage of points of interest
* Storage - for file storage of mp3 files and images
* Authentication - authenticates admin users
* Functions - for optimization of Firestore reads (not implemented)

### Google Maps API - https://developers.google.com/maps/documentation/
This app will use the same map as seen in Google maps. Attributes of the map can be changed to fit the needs of the app such as adding our own markers, changing the style of the map, adding the UX element on top of it, etc. The app may require a search function to look for certain buildings. 
There are no pedestrian paths so using the directions API will be an issue. There are two ways of tackling it:
- Requesting Google to add paths to the university, can take a long time (in progress)
- Creating a path-finding algorithm from scratch (A*)
Google logo must be seen while using the maps, terms and services.
Using the API requires a verified billing Google account using a credit card. The credit card is required to verify the Google account so the account can use the free tier services from Google Maps API, such as using loading the map more than one time a day.

### Geolocation API - https://developers.google.com/maps/documentation/javascript/geolocation
The Geolocation API lets you discover, with the user's consent, the user's location. The Geolocation API also lets you see where the user is and keep tabs on them as they move around, always with the user's consent (and only while the page is open). 

### Progressive Web Apps (PWA) - https://developers.google.com/web/progressive-web-apps/ 
Web apps for mobile that behave like native apps. Using PWA will increase its accessibility and allows a user to quickly access the app for the first time without having to download an app from the app store. The user will have the same experience as if using a native app. PWA has a feature called “Add to home screen” that makes it easy for users to install PWA on their mobile or desktop device.  After the user accepts the prompt, the PWA will be added to their launcher, and it will run like any other installed app.
Developing a PWA will be similar to developing a web application but with certain conditions that need to be met and design the user interface (UI) for mobile such as the need for the app to be responsive (by using UI framework such as bootstrap). There are some risks and restrictions to using PWA over native apps but none are relevant to this mobile app.
Future development - The project was not completed to be a progressive web app but this idea of PWA was in mind when implementing features. The full checklist can be seen here: https://developers.google.com/web/progressive-web-apps/checklist, you can also use the (Lighthouse tool)[https://chrome.google.com/webstore/detail/lighthouse/blipmdconlkpinefehnmjammfjpmpbjk] to automate the checklist to see which features are required.

### ReactJS - https://reactjs.org - https://reactjs.org/docs/react-component.html
React is a Javascript library for building user interfaces.

# Development Guide Getting Started
## Stack
- Language:
  - HTML
  - CSS
  - Javascript (NodeJS)
- Framework and libraries:
  - ReactJS: UI library (https://reactjs.org/)
  - React Router: Client side routing (https://reacttraining.com/react-router/)
  - Firebase: Backend As A Service (https://firebase.google.com)
  - Reactstrap/Bootstrap: CSS framework (https://reactstrap.github.io)
## Good Resources 
* https://blog.bitsrc.io/building-a-todo-app-in-react-with-firebase-and-redux-ba3ab53a671b
* https://www.robinwieruch.de/complete-firebase-authentication-react-tutorial/

## React Router
React Router is a library for client-side routing in React apps. It can be a little difficult to understand hence we will have a quick explanation here. It should be noted that the app only uses basic routing hence it is not necessary to understand every facet of this library to continue working on the app.

**Terminology**
- Routing: Routers determine what should load when a user visits a certain URL. It relates to the URLs and resources and matching components to a URL. 
- Routes - Routers create routes which the user can move to other pages of a website. eg. mywebsite.com/about - page will bring you to an about page and loads only the components for that page.
- Navigation - Are the links to use the routes. They can be a hyperlink or button which the user interacts with to use the route to load onto a new site.

When navigating to a new page eg. the about page, only the specific components for the page will load without needing to fetch the whole page from a server. This allows the page to be fast and dynamic and won’t need to refresh the page when navigating to different parts of the app. This is often used for single-page applications which is ideal for this app.

# Map
Let's use the map as an example of routing. When the user loads the page, they will load the html from `public/index.html`. If you inspect this file, you will see a div element with id=”root”.

```<div id="root"></div>```

In `src/index.js` you will find the root element is referenced and the App component is called, which is from `src/components/App`. We will talk about FirebaseContext later on when we discuss Firebase.

```
import App from "./components/App";
import Firebase, { FirebaseContext } from "./components/Firebase";
 
ReactDOM.render(
  // create top-level Firebase instance
  <FirebaseContext.Provider value={new Firebase()}>
    <App />
  </FirebaseContext.Provider>,
  document.getElementById("root")
);
```

The file `src/components/App` contains all the routing paths to all the webpages in the app.

## Diving into the code
Install these:
NodeJS - https://nodejs.org/en/download/
Getting started
`git clone https://github.com/LightXEthan/uwahs-campus-map`
`npm install` to install the dependencies
Rename the `.env_template` file to `.env` and add the project configuration keys found in the Firebase project settings. See more info below.
`npm start` to start a local server

### Setup the Firebase back-end and Google Maps API
The `env_template` file is for the api keys, add the api keys and rename the file to `.env`, Getting api keys:
* Firebase API
  1. Go to the console: https://console.firebase.google.com
  2. Add a new project
  3. Go to the project settings: http://prntscr.com/ox786z.
  4. Find the Web API Key, scroll down for the project config
  5. Do `firebase login` in console
* Google Maps API
  1. Go to the console: https://console.cloud.google.com
  2. Add Google Maps JavaScript API
  3. Go to library: http://prntscr.com/p09y44
  4. Enable JavaScript Maps API
  5. Go to credentials and find the API Key, a verified billing account is needed to increase the number of map loads from one. To verify, a credit card is needed. There is no upfront costs. Otherwise, the map will have a ‘For Development Purposes’ watermark.

Firestore: Location needs to be set up to be able to use Firestore.
To do that, go to the Firebase project settings, under `Your Project`, there Google Cloud Platform (GCP), select your location.
https://firebase.google.com/docs/projects/locations#default-cloud-location

### To setup firebase
1. `npm -g i firebase-tools` Ensure you have firebase tools installed 
2. Set the CLI to use the project
3. `firebase use --add` login to Firebase
4. `firebase serve` To run on local server
5. `firebase deploy` to deploy the Server for public use

Full Doc: https://github.com/firebase/quickstart-js/tree/master/firestore
Firebase services used: (You only need to select hosting as the other services config files are already available in the code)
* Hosting - to host the website so it is available to the public
* Firestore - for database storage of points of interest
* Storage - for file storage of mp3 files and images
* Functions - for optimization of Firestore reads (not implemented yet)

### Making a new component - with React Router
Let’s say you want to make a new component called documentation that users can access and read about the documentation of the development of the website.

Here is what we’ll need to do:
* Add a component file
* Add the path to the list of routes
* Add a route so users can access the subpage
* Build the component!


1. **Add a component file.**
Add a folder in components called Documentation and add an index.js file. Add a basic react component like the one below. This will look familiar if you have done the ReactJS tutorial.
```
import React from "react";
 
class Documentation extends React.Component {
  render() {
    return (
      <h1>I have a blue name.</h1>
    )
  }
}
export default Documentation;
```

2. **Add the path to the list of routes.**
The src/constants/routes.js file shows the list of routes that can be accessed. Eg. ABOUT can be accessed at “localhost:3000/about”. Add a documentation path in the file.

3. **Add a route so users can access the subpage.**
Now we want to add the route. We can do that in the App component which handles the routing and navigation.
Start by importing the Documentation. This is the component folder name from the folder path relative to App/index.js file. If you are using VSCode you can see the component files when looking for the file after adding “../” http://prntscr.com/pa7fpn

4. **Build the component!**
Now we can build the component. Congratulations! You can now visit the page and see the text you’ve entered. You can complete the ReactJS tutorial to learn more about building a component. You can see the commit for adding the documentation component here: https://github.com/LightXEthan/uwahs-campus-map/commit/b96cd81ebd0a7ce222198c4346b9e3b73ae01e1b

# File structure
- public/
- src/
  - components/
    - About/ - contains the elements for an about page. 
    - Admin/ - Sets up the admin page with a POIForm/POIList
    - App/ - Sets up the routes and links to each major class
    - Firebase/ - Methods for firebase comms and connection to firebase. 
    - Map/ - Displays Google Maps Interface and sets parameters. 
    - MapPage/ - Sets up the Maps interface and App-specific functionality. 
    - MapPOIList/ - Lists the POI’s with search bar at top. 
    - Navigation/ - The Navigation bar at the top of the screen (if Admin)
    - PasswordChange/ - Modal for changing password (init from top button)
    - PasswordForget/ - Sets up the page for forgot password email. 
    - POIEditForm/ - Sets up the modals for editing POI’s in the admin FE. 
    - POIForm/ - Sets up the modals for adding a new POI in admin FE. 
    - POIList/ - Lists the POI’s in the database. 
    - SignIn/ - Admin Sign in Page functionality. 
    - SignOut/ - Button and handler for Firebase Sign Out. 
  - constants/ - Links in with the App/ Routing. 
  - index.js - Tells the DOM to render the whole app. 
  - serviceWorker.js - PWA-like functionality, most serviceWorker stuff Not in use. 
- .env_template - Holds the API Keys after renaming to `.env`
- .gitignore - Tells git to ignore specific files
- Azure-pipelines.yml - Azure CI pipeline
- cors.json
- firebase.json
- firebase.index.json
- firestore.rules
- package.json
- Storage.rules

# Sections - Made up of components
* Map
  * Map
  * MapPage
  * MapPOIInfo
  * MapPOIList
  * Navigation

* Admin Front
  * Admin
  * PasswordChange
  * PasswordForget
  * POIEditForm
  * POIList
  * Session
  * SignIn
  * SignOut

* Firebase
  * Firebase

* Other
  * App - Provides navigation and routes to pages within the website.
  * About

## Map Front
Relevant components:
* Map
* MapPage
* MapPOIInfo
* MapPOIList
* Navigation

Google Maps is used to display the map on the app using an API key. 
The Map/index.js file contains the components for loading the app and includes a marker for showing the current location. The map gets the poi list from the POIList component which contains a list of poi data. 
![.](http://prntscr.com/pfv5xl)

The MapPOIInfo/index.js file contains the components for the point of interest info screen, it retrieves the poi data such as name, description, images and audio displaying them for the user.

## Admin Front
Relevant components:
* Admin
* PasswordChange
* PasswordForget
* Session
* SignIn - responsible for the sign-in form and submission of email and password
* SignOut

Authentication is provided by Firebase Authentication which is implemented using SDKs and UI libraries to authenticate users. In this app, email authentication was implemented. You can see more information in the Firebase Authentication documentation.

## Firestore
Firestore is a back-end database service that is managed by firebase. Firestore is full of ‘documents’ which hold data that is stored in a simple way that is flexible and scalable. 
More info in the Firestore docs, about structures.

### Firestore data structure
Components that use this structure
* Map-front
  * Load poi to show markers on the map (currently all info in doc)
  * Load image/description/audio in the poi info tab
* Admin-front
  * Making new poi
  * Editing poi
  * Deleting poi
  * Deleting file from poi

### Data structure

**Collection poi**
* Document: random-id
  * Name: “Barry J Marshall”
  * Location: [31S,115E]
  * Last_modified: last modified
  * Date_added: date added
  * Description
  * Audio: [url_audio1, url_audio2] (delete after implementing below)
  * Image: [url_image1, url_image2] (delete after implementing below)
  * Array: audioArray
    * [0] {name: "", url: "", metaID: "", description: “”}
  * Array: imageArray
    * [0] {name: "", url: "", metaID: "", description: “”}
    * [1] {name: "", url: "", metaID: "", description: “”}

**Collection: Files**
* Document: metadataID Audio1
  * Name
  * Description
  * filetype
  * filepath (for deletion)
  * Number of references
  * Date added
* Document: metadataID Image1
  * Name
  * Description
  * filetype
  * filepath (for deletion)
  * Number of references
  * Date added

Images and audio files are stored as maps that hold the name, url, metaid. The maps are stored in image and audio arrays. 
The metadata of each file will be stored in a separate collection that holds description, name, filetype, filepath,(number of references), date added. This is used to delete files.
This allows less complex coding for the reading of photo names/descriptions in the front-end and admin-back. This allows easy reading for the name of an image without having to search all documents in the files collection for the image’s title each time an image is loaded. Timestamps are appended to the name when uploading to the firebase storage to make them unique, so the same file can be uploaded multiple times in the event that an image is used twice.

### Working on map-back uploading files - Done
Problem:
Files cannot be directly uploaded into Firestore. Firestore documents are too small.
Fix:
Files are stored in firebase storage, then the download link to the file is added to a Firestore document.
Resources:
* https://stackoverflow.com/questions/49529957/uploading-and-downloading-files-to-from-google-cloud-firestore
* https://www.youtube.com/watch?v=SpxHVrpfGgU&ab_channel=Firebase
* https://firebase.google.com/docs/firestore/manage-data/data-types
* https://programmingwithmosh.com/javascript/react-file-upload-proper-server-side-nodejs-easy/
* https://firebase.google.com/docs/storage/web/upload-files

### About documentation
https://chromium.googlesource.com/chromium/src/+/master/docs/documentation_best_practices.md

### Setting the repo to public - (As suggested by the mentor) Done
In the first mentor meeting, he mentioned that future employers can view the repo to see the work you’ve done on the project. 
Going public: https://docs.microsoft.com/en-us/azure/devops/organizations/public/make-project-public?view=azure-devops&viewFallbackFrom=vsts
Checklist before going public: https://docs.microsoft.com/en-us/azure/devops/organizations/public/migration-checklist?view=azure-devops

### Optimizing Firestore reads using Firebase Functions - for future development
Minimizing the number of reads is ideal for an app that may have all points of interest as document reads. There are many benefits of optimizing the amount of data such as faster loading of the app, less data downloaded by the users and more. Document reads also cost money, and if not done properly, it is possible to hit the free tier limit with just a small amount of users.

In our case, reads are very frequent for poi and deletes are very infrequent. So having metadata stored in a separate collection prevents the user from reading unused data, and gives access for the admin to delete the file. There are plans for future development to use firebase functions to reduce all the poi to a single document to only store enough information so it can display all the poi on the map.

Recommend using the Firebase Functions for loading all poi with one document read.
This function would hold all points in a single document with only name, long, lat, metaid (to refer back to the poi doc). This would be used for loading a map markers without having to iterate through all documents. This will reduce the number of document reads.

References: [Firestore structure video](https://www.youtube.com/watch?v=o7d5Zeic63s), [How to NOT get a 30K Firebase Bill](https://www.youtube.com/watch?v=Lb-Pnytoi-8), [Firestore docs](https://firebase.google.com/docs/firestore), [Pricing](https://cloud.google.com/firestore/pricing)

### Testing - for future development discontinued due to time constraints
Creating tests for `npm test` can be added to the azure pipeline CI which will perform automated tests for each pull request, ensuring merging does not prevent any functionality in the master branch. 
To lookup: Azure pipeline, CI, Jest, 

View docs in Google Docs Form: https://docs.google.com/document/d/1KBm7-WoN9Ej_YCd167hBMFTxSYeOZo-kPdkqS3dOfWc

