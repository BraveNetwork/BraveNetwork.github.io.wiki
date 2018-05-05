To build just the commands page for use on VPS, follow these instructions.

## 1. Clone the repo

`git clone https://github.com/BraveNetwork/BraveNetwork.github.io.git`


## 2. Change into the repo directory

`cd BraveNetwork.github.io`


## 3. Install the necessary node modules (may take a while)

`npm install`


## 4. Run a local server to preview your website

`npm run start`


## 5. Make your changes to the following files

- Edit `src/config.js` to set homeURL
    - ex: `https://bravenetwork.org/`
- Edit `package.json` to set homepage. 
    - Should be same as homeURL but with the `/commands` appended
    - ex: `https://bravenetwork.org/commands`
- Edit `src/App.js` to replace the Home route with the CommandList route:

> ```js
> <Route exact path="/" component={Home} />
> <Route path="/commands" component={CommandList} />
> ```
> becomes
> ```js
> <Route exact path="/commands" component={CommandList} />
> ```

- Edit `src/components/SocialLinkSet.js` to change the social links and icons
- Edit `src/components/NavMenu.css` to change the styling of NavMenu and SocialLink components
- Edit `public/index.html` and `public/manifest.json` to change parts of the root HTML template

## 6. Run the build script to generate the static site

`npm run build`


## 7. Test the build on a local server

Make a temporary directory for testing the generated site
`mkdir ../TEST_HTML/commands`

Copy the generated site into the temporary directory
`cp -r build/* ../TEST_HTML/commands`

Change into the temporary directory
`cd ../TEST_HTML`

Run a local server
`python -m http.server`

Go to `localhost:8000/commands` to see the local site

## 8. Deploy to host

Copy the contents of `build/` into your host's `public_html/commands/`