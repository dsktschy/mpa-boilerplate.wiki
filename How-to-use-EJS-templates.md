[日本語](https://translate.google.com/translate?sl=en&tl=ja&u=https://github.com/dsktschy/mpa-boilerplate/wiki/How-to-use-EJS-templates)

If using Windows, consider using [WSL2](https://docs.microsoft.com/en-us/windows/wsl/). Because commands in this article are for MacOS or Linux.

## 1. Select CSS preprocessor
- PostCSS(Tailwind)
  - [Download main branch](/dsktschy/mpa-boilerplate/archive/refs/heads/main.zip)
- SCSS
  - [Download scss branch](/dsktschy/mpa-boilerplate/archive/refs/heads/scss.zip)

## 2. Setup
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Duplicate .env-sample, and rename it to .env
  ```bash
  cp .env-sample .env
  ```
- Install dependencies
  ```bash
  npm i
  ```

## 3. Develop
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Start development server
  ```bash
  npm run dev
  ```
- _[Browser]_ Open [http://localhost:3000](http://localhost:3000)
- Edit in src/ and public/

## 4. Output production files
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Output production files to dist/
  ```bash
  npm run build
  ```

## To add templates
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Create new files
  ```bash
  cp src/templates/index.ejs src/templates/new.ejs
  cp src/assets/styles/index.css src/assets/styles/new.css
  cp src/assets/scripts/index.ts src/assets/scripts/new.ts
  ```
- Edit new template
  ```bash
  vi src/templates/new.ejs
  ```
  - Update link tag
    ```diff
    - <link href="<%= $_('assets/styles/index.css') %>" rel="stylesheet" />
    + <link href="<%= $_('assets/styles/new.css') %>" rel="stylesheet" />
    ```
  - Update script tag
    ```diff
    - <script src="<%= $_('assets/scripts/index.js') %>"></script>
    + <script src="<%= $_('assets/scripts/new.js') %>"></script>
    ```
- Edit webpack.config.js
  ```bash
  vi webpack.config.js
  ```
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
    +   'assets/scripts/new': path.resolve(
    +     __dirname,
    +     `${process.env.WEBPACK_SRC_RELATIVE_PATH}/assets/scripts/new.ts` // or .js
    +   ),
    +   'assets/styles/new': path.resolve(
    +     __dirname,
    +     `${process.env.WEBPACK_SRC_RELATIVE_PATH}/assets/styles/new.css` // or .scss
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
    +     `${process.env.WEBPACK_SRC_RELATIVE_PATH}/templates/new.ejs`
    +   ),
    +   filename: 'new.html',
    +   inject: false,
    +   templateParameters: {}
    + }),
    ```

## To include partial templates
- Find and setup reliable webpack loader for EJS
  - HtmlWebpackPlugin is standard, but it does not provide inlucde feature
- Consider using [Next](https://nextjs.org/) or [Nuxt](https://nuxtjs.org/) instead of this boilerplate