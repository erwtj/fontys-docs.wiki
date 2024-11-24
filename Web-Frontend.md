The frontend of this application is a Vue Single Page Web Application that interfaces with the different parts of the backend.

# General Information
The frontend is a Vue project made with Vite. Vite helps with developement enabling hot reloading, faster build times and scraps the need for bundlers during development. The code itself is primarily written in TypeScript since it is easier to maintain once the codebase begins expands. NPM is used to install dependencies and run scripts.     

# Setup
To install and execute the project you need to [clone the repo](https://github.com/ikno-the-box-guy/fontys-docs/wiki/The-Repository#cloning-the-repository) first. After cloning you´d want to navigate to the docs-page directory. Start by installing the dependencies using the ``npm install`` command. There should now be a node_modules directory. 

Now that you have your dependencies installed you can almost run the project for the first time. But before you do you need to have a ``.env`` file. You can create a basic environment file or create one for development and production specifically. No matter which way you do it, you need the following fields in your environment file:
``` .env
VITE_AUTH_API_URL=YOUR_AUTH_API_URL
VITE_DOC_API_URL=YOUR_DOC_API_URL
```  
Replace the placeholder values after the equal signs with your actual information.

After this you should be correctly setup, you can choose to run the project locally by executing the command ``npm run dev`` or you can choose to build it with ``npm build``. 

# Design Choices
## Fontys Styling
Because this website was made at Fontys, the decision was made to follow the Fontys styling guidelines. This means using the Fontys colors, logo and typography guidelines. These guidelines can be found on Fontys' [very own website](https://www.fontys.nl/Fontys-Huisstijl-Positionering-en-profilering-1/Downloads-1.htm).

![Example of the file explorer page](https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/Explorer.png)
## Responsiveness 
![Example of explorer page on mobile](https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/mobile.png)
## Clear UI
## User Feedback
In order to make my application more user friendly, I asked some people to give me feedback. Some of these following points came to light: 

- Back arrow on edit page
- Label preview area on edit page
- Submit file and doc name with enter
- Automatically put cursor in text field of edit page
- Show full directory tree
- Show more clearly that left side is directories and right is documents, maybe with icons

These issues have been addressed in commit [#8f1b358](https://github.com/ikno-the-box-guy/fontys-docs/commit/8f1b35892f91aabd2c595d13edff6b2eae6c520a)

# Dependencies
This project relies on several libraries installed via npm:

* heroicons
* vueuse
* axios
* dotenv
* vue
* vue-final-modal
* vue-router
* vue3-popper
* tailwind
* vite

A huge thank you to anyone who has worked on one of these projects/libraries/plugins.