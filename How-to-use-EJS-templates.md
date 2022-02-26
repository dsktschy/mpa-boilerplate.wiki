[日本語](https://translate.google.com/translate?sl=en&tl=ja&u=https://github.com/dsktschy/mpa-boilerplate/wiki/How-to-use-EJS-templates)

## 1. Select CSS preprocessor
- PostCSS(Tailwind)
  - Use [main branch](/dsktschy/mpa-boilerplate)
- SCSS
  - Use [scss branch](/dsktschy/mpa-boilerplate/tree/scss)

## 2. Copy this repository
- To host on GitHub
  - [Copy repository as template](/dsktschy/mpa-boilerplate/generate)
- To host on other (GitLab, Bitbucket, CodeCommit, etc.)
  - [Download PostCSS(Tailwind) branch](https://github.com/dsktschy/mpa-boilerplate/archive/refs/heads/main.zip)
  - [Download SCSS branch](https://github.com/dsktschy/mpa-boilerplate/archive/refs/heads/scss.zip)

## 3. Setup
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Duplicate .env-sample, and rename it to .env
- Install dependencies
  ```bash
  npm i
  ```

## 4. Develop
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Start development server
  ```bash
  npm run dev
  ```
- Open [http://localhost:3000](http://localhost:3000) on browser
- Edit src/ and public/

## 5. Output production files
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Output production files to dist/
  ```bash
  npm run build
  ```

## To add pages
- Create new files
  - Add page templates to src/templates/
  - Add page styles to src/assets/styles/
  - Add page scripts to src/assets/scripts/
- Edit webpack.config.js
  - Add new script entries and style entries to entry option
    ```diff
      entry: {
        'assets/scripts/index': path.resolve(
          __dirname,
          `${process.env.WEBPACK_SRC_RELATIVE_PATH}/assets/scripts/index.ts` // or .js
        ),
        'assets/styles/index': path.resolve(
          __dirname,
          `${process.env.WEBPACK_SRC_RELATIVE_PATH}/assets/styles/index.css` // or .scss
    +   ),
    +   'assets/scripts/new-page': path.resolve(
    +     __dirname,
    +     `${process.env.WEBPACK_SRC_RELATIVE_PATH}/assets/scripts/new-page.ts` // or .js
    +   ),
    +   'assets/styles/new-page': path.resolve(
    +     __dirname,
    +     `${process.env.WEBPACK_SRC_RELATIVE_PATH}/assets/styles/new-page.css` // or .scss
        )
      },
    ```
  - Add new HtmlWebpackPlugin settings to plugins option
    ```diff
      new HtmlWebpackPlugin({
        template: path.resolve(
          __dirname,
          `${process.env.WEBPACK_SRC_RELATIVE_PATH}/templates/index.ejs`
        ),
        filename: 'index.html',
        inject: false,
        templateParameters: {}
      }),
    + new HtmlWebpackPlugin({
    +   template: path.resolve(
    +     __dirname,
    +     `${process.env.WEBPACK_SRC_RELATIVE_PATH}/templates/new-page.ejs`
    +   ),
    +   filename: 'new-page.html',
    +   inject: false,
    +   templateParameters: {}
    + }),
    ```

## To include partial templates
- Find and setup reliable webpack loader for EJS
  - HtmlWebpackPlugin is standard, but it does not provide inlucde feature
- Consider using [Next](https://nextjs.org/) or [Nuxt](https://nuxtjs.org/) instead of this boilerplate