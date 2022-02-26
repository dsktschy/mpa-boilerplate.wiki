[日本語](https://translate.google.com/translate?sl=en&tl=ja&u=https://github.com/dsktschy/mpa-boilerplate/wiki/How-to-use-EJS-templates)

## Select CSS preprocessor
- PostCSS(Tailwind)
  - Use [main branch](/dsktschy/mpa-boilerplate)
- SCSS
  - Use [scss branch](/dsktschy/mpa-boilerplate/tree/scss)

## Copy this repository
- To host on GitHub
  - [Copy repository as template](/dsktschy/mpa-boilerplate/generate)
- To host on other (GitLab, Bitbucket, CodeCommit, etc.)
  - [Download PostCSS(Tailwind) branch](https://github.com/dsktschy/mpa-boilerplate/archive/refs/heads/main.zip)
  - [Download SCSS branch](https://github.com/dsktschy/mpa-boilerplate/archive/refs/heads/scss.zip)

## Setup
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Duplicate .env-sample, and rename it to .env
- Install dependencies
  ```bash
  npm i
  ```

## Develop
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

## Output production files
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Output production files to dist/
  ```bash
  npm run build
  ```

## Increase pages
- Create new page templates in src/templates/
- Edit webpack.config.js
  - Add new script entries and style entries to entry option
  - Add new HtmlWebpackPlugin settings to plugins option

## Include partial templates
- Consider using [Next](https://nextjs.org/) or [Nuxt](https://nuxtjs.org/)
- Find and setup reliable webpack loader for EJS
  - HtmlWebpackPlugin is standard, but it does not provide inlucde feature