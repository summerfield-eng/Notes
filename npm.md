# npm

**npm** is a package manager - it is a giant repository of plugins, libraries and other tools, which provides us with a command-line tool we can use to install these tools (that we call “packages”) in our applications. We will then have all our installed packages’ code locally, which we can import into our own files.

## package.json

**npm** revolves around a file called `package.json`. It’s a JSON file containing information about our project, such as its name or any dependencies and their version numbers. npm can read this file and do things such as install all of the listed dependencies with the correct versions, and running commands that you’ve set as an npm script.

```json
{
  "name": "curriculum",
  "version": "1.0.0",
  "description": "[The Odin Project](https://www.theodinproject.com/) (TOP) is an open-source curriculum for learning full-stack web development. Our curriculum is divided into distinct courses, each covering the subject language in depth. Each course contains a listing of lessons interspersed with multiple projects. These projects give users the opportunity to practice what they are learning, thereby reinforcing and solidifying the theoretical knowledge learned in the lessons. Completed projects may then be included in the user's portfolio.",
  "scripts": {
    "lint": "markdownlint-cli2",
    "fix": "markdownlint-cli2 --fix"
  },
  "license": "CC BY-NC-SA 4.0",
  "devDependencies": {
    "markdownlint-cli2": "^0.12.1"
  }
}
```

## package.json fields

### Required `name` and `version` fields

A `package.json` file must contain `"name"` and `"version"` fields.

The `"name"` field contains your package's name and must be lowercase without any spaces. May contain hyphens, dots, and underscores.

The `"version"` field must be in the form x.x.x and follow the semantic versioning guidelines.

### Author field

If you want inclusive package author information, in the "author" field use the following format (email and website are both optional):

Your Name <email@example.com> (https://example.com)

```json
{
  "name": "my-awesome-package",
  "version": "1.0.0",
  "author": "Your Name <email@example.com> (https://example.com)"
}
```

### Creating a `package.json`

To create a `package.json` file, go to your package and type `npm init` on the terminal.

This will give prompts that you will answer. Life filling up a form.

### npm tools

#### Webpack

**Webpack** is one of the most popular JavaScript bundlers. In the ES6 modules lesson, we learned what an entry point is, what a dependency graph is, and how to add an entry point file to HTML as a module script. With bundling, the same concepts of entry points and dependency graphs apply: we provide the bundler with an entry point. It then builds a dependency graph from that file, combines all relevant files together, and then outputs a single file with all the necessary code included.

In order to use webpack, we need to install it first:

`npm install webpack webpack-cli --save-dev`

We would also want a Webpack configuration file, which will contain all the details we need for bundling, such as the entry point, the output destination, and anything like plugins and loaders.

```json
// webpack.config.js
import path from "node:path";

export default {
  mode: "development",
  entry: "./src/index.js",
  output: {
    filename: "main.js",
    path: path.resolve(import.meta.dirname, "dist"),
    clean: true,
  },
};
```

Below are the tools you can use in `webpack`

1. `html-webpack-plugin`  
   This is for handling HTML.  
   `npm install --save-dev html-webpack-plugin`

```json
// webpack.config.js
import path from "node:path";
import HtmlWebpackPlugin from "html-webpack-plugin";

export default {
  mode: "development",
  entry: "./src/index.js",
  output: {
    filename: "main.js",
    path: path.resolve(import.meta.dirname, "dist"),
    clean: true,
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: "./src/template.html", // replace the location
    }),
  ],
};

```

1. `style-loader css-loader`  
    This is for handling css.  
    `npm install --save-dev style-loader css-loader
`

```json
// webpack.config.js
import path from "node:path";
import HtmlWebpackPlugin from "html-webpack-plugin";

export default {
  mode: "development",
  entry: "./src/index.js",
  output: {
    filename: "main.js",
    path: path.resolve(import.meta.dirname, "dist"),
    clean: true,
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: "./src/template.html",
    }),
  ],
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },
};
```

Import the styles to the entry point

```js
// src/index.js
import "./styles.css";
```

## Reference

[Create a package.json](https://docs.npmjs.com/creating-a-package-json-file)  
[TOP: Webpack](https://www.theodinproject.com/lessons/javascript-webpack)
