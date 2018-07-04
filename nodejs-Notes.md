## Contents
- [Working with Node.js](#working-with-nodejs)
- [Working with NPM](#working-with-npm)
- [package.json](#package-json)
- [yarn](#yarn)
- [Useful Links](#useful-links)
  - [react](#react)
- [Tutorials](#tutorials)
  - [Web Scrapping](#web-scrapping)
  - [real-time](#real-time)
  - [v8](#v8)
  - [GraphQL](#graphql)
- [TODOs](#todos)

<a href="working-with-eslint"></a>

## Working with [eslint](https://eslint.org)

To setup a `$USER`, ie. a global configuration file for eslint for a particular user that will be used for pretty much every Node.js project, or `.js` / `.jsx` file, create `~/.eslintrc`, which can be formatted using JSON. 👍

> If a particular ECMAScript project does not contain a local eslint configuration file, then eslint will traverse up the file heirarchy to look for a configuration file until eslint reaches the `$USER`'s home directory.

To setup a ECMAScript project to use a local eslint configuration file, eslint provides a wizard by running the below command in the project root.

```
eslint --init
```

<a href="using-node-with-nvim"></a>

## Using Node.js with Neovim

To install the Node.js provider package for Neovim make sure the **neovim** package has been install using a Node.js package manager.

```
npm -g i neovim
```

<a href="working-with-nodejs"></a>

## Working with Node.js

To update a vulnerable package contained within a `package.json` file

```fish
npm install mr-fancy-package@42.0 --save
```

The above command will explicity define the package within the `package.json` file.

> Node.js v10.0.0 ships with NPM v5.6.0 if downloading the `.pkg` install.

> In the past certain NPM modules / packages can create a `.v8flags.{version}.{md5-hash-of-username}.json within the users home directory.  These files can safely be deleted. see [this](https://stackoverflow.com/questions/34612415) for more information.

<a href="working-with-npm"></a>

## Working with NPM

To update NPM to latest stable release

```fish
npm install npm@latest -g
```

To install a NPM package / module globally for a user on the system that should be accessible via the `$PATH`

> If the NPM prefix is not set, the homebrew version of Nodejs / NPM will put global packages with in `/usr/local/bin`

```fish
npm install -g [name-of-package]
```

ie.

```fish
npm install -g create-react-app
```

To uninstall a npm package / module from a project.

```fish
npm uninstall [module] --save
```

To list all globally installed packages for a node instance

```fish
npm -g ls --depth=0
```

<a href="package-json"></a>

## package.json
What are the differences between **devDependencies** and **dependencies** in _package.json_<br />
**dependencies** are installed for both _production_ and _development_.
> see [🙈](https://stackoverflow.com/a/22004559/708807) for a more detailed explanation.

<a href="yarn"></a>

## [Yarn](https://yarnpkg.com/en/)

> ⚠️  Before installing a global package with yarn installed via homebrew, make sure the `global bin` and `global prefix` have been set, ie.

```fish
yarn config set prefix ~/.config/yarn
```

```fish
yarn config set bin -g ~/.config/yarn/bin
```

The above settings can be verified / checked with

```fish
yarn global dir
```

```fish
yarn global bin
```

To install a package / module globally using yarn

```fish
yarn global add [mr-fancy-node-module]
```

ie.

```fish
yarn global add create-react-app
```

The above installation command should place the `create-react-app` binary within `~/.config/yarn/bin/`

The dependencies, ie. `node_modules` for `create-react-app` should be within `~/.config/yarn/global/node_modules`

To list globally installed modules ie. packages within yarn

```
yarn global list
```

<a href="useful-links"></a>

## Useful Links

- [YouTube - JavaScript's event loop](http://latentflip.com/loupe/?code=JC5vbignYnV0dG9uJywgJ2NsaWNrJywgZnVuY3Rpb24gb25DbGljaygpIHsKICAgIHNldFRpbWVvdXQoZnVuY3Rpb24gdGltZXIoKSB7CiAgICAgICAgY29uc29sZS5sb2coJ1lvdSBjbGlja2VkIHRoZSBidXR0b24hJyk7ICAgIAogICAgfSwgMjAwMCk7Cn0pOwoKY29uc29sZS5sb2coIkhpISIpOwoKc2V0VGltZW91dChmdW5jdGlvbiB0aW1lb3V0KCkgewogICAgY29uc29sZS5sb2coIkNsaWNrIHRoZSBidXR0b24hIik7Cn0sIDUwMDApOwoKY29uc29sZS5sb2coIldlbGNvbWUgdG8gbG91cGUuIik7!!!PGJ1dHRvbj5DbGljayBtZSE8L2J1dHRvbj4%3D)

<a href="react"></a>

### react

- [facebook.com - future of react](https://www.facebook.com/plugins/video.php?href=https%3A%2F%2Fwww.facebook.com%2Freact%2Fvideos%2F1552821821462886%2F&show_text=0&width=560&mute=0)

<a href="tutorials"></a>

## Tutorials

- [medium.com - building a CLI app using node.js](https://tech.cars.com/developing-command-line-tools-in-node-js-14eeb1ac877e)
- [codeburst.io - 25 Useful Node.js Tutorials _March 13, 2018_](https://codeburst.io/25-node-js-tutorials-1db3b1da0260)
- [All about Node.js](https://codeburst.io/all-about-node-js-you-wanted-to-know-25f3374e0be7)
- [Using OAuth with Express & Node](http://ranjithnair.github.io/2018/01/30/Oauth-Express.html)

<a href="web-scrapping"></a>

### Web Scrapping

- [A Guide to Automating & Scraping the Web with JavaScript](https://codeburst.io/a-guide-to-automating-scraping-the-web-with-javascript-chrome-puppeteer-node-js-b18efb9e9921)

<a href="real-time"></a>

### real-time

- [Going real time with Socket.IO](https://codeburst.io/going-real-time-with-socket-io-node-js-and-react-3e0f02d3d447)
- [medium - Building a Node.js WebSocket Chat App with Socket.io and React](https://itnext.io/building-a-node-js-websocket-chat-app-with-socket-io-and-react-473a0686d1e1)

<a href="v8"></a>

### V8

- [Node.js V8 internals](https://codeburst.io/node-js-v8-internals-an-illustrative-primer-83766e983bf6)

<a href="graphql"></a>

### GraphQL

- [How GraphQL Replaces Redux](https://hackernoon.com/how-graphql-replaces-redux-3fff8289221d)

- [Securing a GraphQL API from malicious queries](https://dev-blog.apollodata.com/securing-your-graphql-api-from-malicious-queries-16130a324a6b)

<a href="todos"></a>

## TODOs
- [ ] Review all links recently added.
