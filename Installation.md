# Installation

Depending on your environment execute the following code in the terminal:

```bash
npm i -g react-dir-router@latest
```

or

```bash
sudo npm i -g react-dir-router@latest
```
It will install the `rdr` CLI inside your system so that you can use it anywhere and anytime.
 For initializing a new project you will need to create a default configuration file using the following command:

```bash
rdr init
```

To start using Directory Router, place components that you want to use as pages inside the `src/pages` directory and run:

```bash
rdr route
```

It will generate a `route.js` file which you can import inside the layout or index file of your application.