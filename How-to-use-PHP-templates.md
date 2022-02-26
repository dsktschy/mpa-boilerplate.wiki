[日本語](https://translate.google.com/translate?sl=en&tl=ja&u=https://github.com/dsktschy/mpa-boilerplate/wiki/How-to-use-PHP-templates)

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
- Duplicate .env-sample, rename it to .env, and edit it
  ```diff
  - # WEBPACK_BROWSER_SYNC_PROXY=http://127.0.0.1:8000
  + WEBPACK_BROWSER_SYNC_PROXY=http://127.0.0.1:8000
  ```
- Install dependencies
  ```bash
  npm i
  ```

## Develop
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Start web server to run PHP
  - [Built-in web server](https://www.php.net/manual/features.commandline.webserver.php)
    ```bash
    php -S 127.0.0.1:8000 -t dist/
    ```
  - [XAMPP](https://www.apachefriends.org/)
  - [MAMP](https://www.mamp.info/)
    - Set same port number to 8000
    - Set document root to dist/
    - Start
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
- Create new page templates in public/
- Edit webpack.config.js
  - Add new script entries and style entries to entry option