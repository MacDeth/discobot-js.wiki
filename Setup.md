# Before Installing
### Getting the files in the right places
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

### Setting up your Google API stuff
Make sure your `config.js` file is filled out properly, you will need to create this yourself. You can find the template in your installation folder, named `config.js.example`. You can get a Google API key at https://console.developers.google.com/project by creating a project. Then, in the API Manager for the project, enable the YouTube Data API v3 and the Custom Search API.

Make sure that you've set up a Custom Search Engine at https://cse.google.com/ Apparently you can create one without initially specifying a website, but I haven't tested this. Once you set that up, you can find the id under the "Basic" tab after clicking a button labelled "Search engine ID". Make sure that image search is enabled for the custom search engine. Also, make sure that the dropdown for "Sites to search" is set to "Search the entire web but emphasize included sites".

# Installation
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

# Managing with PM2
We recommend that you manage this bot with PM2 once you have it set up correctly. This makes it easy to update when revisions do come to the bot. There are many advantages to using pm2. The project can be found at https://github.com/Unitech/pm2