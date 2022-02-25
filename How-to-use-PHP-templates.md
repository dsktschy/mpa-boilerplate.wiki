[日本語](https://translate.google.com/translate?sl=en&tl=ja&u=https://github.com/dsktschy/mpa-boilerplate/wiki/How-to-use-PHP-templates)

## Select CSS preprocessor
- PostCSS(Tailwind)
  - Use [main branch](/dsktschy/mpa-boilerplate)
- SCSS
  - Use [scss branch](/dsktschy/mpa-boilerplate/tree/scss)

## Copy this repository
- If using GitHub
  - Click ["Use this template"](/dsktschy/mpa-boilerplate) to create new repository
  - Click ["Code"](/dsktschy/mpa-boilerplate) and clone new repository
- If using Other (GitLab, Bitbucket, CodeCommit, etc.)
  - Click ["Code" > "Download ZIP"](/dsktschy/mpa-boilerplate)
  - Push it your Git repository

## Setup
- Move to project root
```bash
cd /path/to/mpa-boilerplate/
```
- Duplicate .env-sample, rename it to .env, and edit it
  - Uncomment WEBPACK_BROWSER_SYNC_PROXY variable, and set URL of web server to run PHP on your machine ([Built-in web server](https://www.php.net/manual/features.commandline.webserver.php), [XAMPP](https://www.apachefriends.org/), [MAMP](https://www.mamp.info/), etc.)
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
- Start web server to run PHP on your machine
  - [Built-in web server](https://www.php.net/manual/features.commandline.webserver.php)
    - Start with document root option
    ```bash
    php -S 127.0.0.1:8000 -t dist/
    ```
  - [XAMPP](https://www.apachefriends.org/)
  - [MAMP](https://www.mamp.info/)
    - Set same port number as WEBPACK_BROWSER_SYNC_PROXY variable
    - Set document root to project root
    - Start from control panel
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