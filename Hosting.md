# Overview

In order for our webpage to be accessed over the internet, our team utilized Firebase Hosting to host our web app. 

## Functionality

Firebase host our site through our Google Firebase project instance. There are a few key pieces of code needed to create the production build and deploy firebase:

1. npm run build
> This command will create a production version of the React project. Firebase Hosting deploys the "build" directory, which is created from running this command

2. firebase deploy
> This command will read the "build" directory with the updated production React project. Then, it will deploy the production build to Google Firebase and provide a custom domain for the project.
