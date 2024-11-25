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

> An example of the file explorer page, as seen on desktop
## Responsiveness 
To the right you can see an example of what the file explorer page looks like on mobile.
Having the page be responsive is awfully important. If the page cant be used on mobile, people cant quickly check their notes on their phone, or make small edits on the go. 

The website dynamically moves, removes and scales elements based on the browser size. This way everything stays readable and less cluttered on mobile. The logo in the navbar, the padding on the sides and the directory/document lists are aligned vertical for example. On desktop you´d usually want to follow a horizontal flow/layout while on mobile its mostly vertical. You also need to make sure buttons and fields are large enough on mobile, since touchscreen is mostly used on smaller devices.

Now that we know what good responsivity is, how do we actually implement it? Tailwind is used as a css framework. This allows for quick styling using classes, but is also great for size dependent styling. Take this snippet of the explorer page for example:

```html
<div class="flex flex-col md:flex-row w-full space-y-4 md:space-x-4 md:space-y-0">
    <div class="flex-col w-full md:w-1/2 rounded-lg border-2 p-4">
        ...
    </div>
    <div class="flex-col w-full md:w-1/2 rounded-lg border-2 p-4">
        ...
    </div>
</div>
```

These divs default to being layed out vertically. They take up the full width and are in a parent ``flex-col``. But when the device has a medium or larger width, then it turns into a ``flex-row`` and the divs take up half the width. This makes it so on any device, medium or larger, the divs are layed out horizontally. Using size prefixes (e.g. sm, md, lg, etc.) allows you to apply any conditional styling you want, like hiding elements on small devices:

```html
<li class="hidden sm:block mr-8">
``` 

<img align="right" alt="Example of explorer page on mobile" src="https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/mobile.png" width="256">

## Clear UI
## User Feedback
User feedback plays an important part in developing a user friendly application. For this reason several people have been asked to give feedback on the current UI. These following points came to light: 

- [x] Back arrow on edit page
- [x] Label preview area on edit page
- [x] Submit file and doc name with enter
- [x] Automatically put cursor in text field of edit page
- [x] Show full directory tree
- [x] Show more clearly that left side is directories and right is documents, maybe with icons

There are mainly problems regarding navigation and interaction. That's why it's so important to ask for feedback from someone who is totally unfamiliar with the program; if they can navigate it properly without having to explain much, then it's a useable program. 

These issues have since been addressed in commit [#8f1b358](https://github.com/ikno-the-box-guy/fontys-docs/commit/8f1b35892f91aabd2c595d13edff6b2eae6c520a)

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