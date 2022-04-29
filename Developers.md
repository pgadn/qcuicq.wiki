# Overview

This page is intended for developer use. This page includes instructions for developing locally, packaging steps, etc.

# Installation

### Clone Project

Clone project via [https://github.com/pgadn/qcuicq.git](https://github.com/pgadn/qcuicq.git)
```
$ git clone https://github.com/pgadn/qcuicq.git
```

### Install Dependencies
```
$ npm install
```

# Storybook

We use [Storybook](https://storybook.js.org/) o explore the UI component locally during development. This saves us time from needing to compile and build the project and use the build files in order to test our code changes. This makes developer easier.

We may create our own storybook entry for testing any component we have created. This is also good for allowing other developers to be able to test what you have developed.

For more information on how to use storybook, check out their [official documentation](https://storybook.js.org/docs/react/get-started/introduction).

# Rollup

For faster, seamless packaging, we use [Rollup](https://rollupjs.org/) to bundle our project in preparation for publishing to NPM.

If we are ready to bundle our project, we run the following code:
```
$ npm run build-lib
```

The above code will execute `rollup -c` command, which will bundle our project and save them inside `./dist` folder in project root.
For details on how our project is managed, see `rollup.config.js` file located in project root.

> **CAUTION**
>
> We do not just bundle the project anytime based on our individual convenience. We must follow some sort of protocol and schedule for when to execute the build command, and we only bundle when all updates from developers are ready for publishing to NPM.
>
> This makes sure that the version we publish contains working changes and features intended for particular release.