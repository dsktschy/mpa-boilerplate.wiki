[日本語](https://translate.google.com/translate?sl=en&tl=ja&u=https://github.com/dsktschy/mpa-boilerplate/wiki/How-to-use-with-WordPress)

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
- If using Local, create self-signed certificate, and import it to browser
- Duplicate .env-sample, rename it to .env, and edit it
  ```bash
  cp .env-sample .env
  vi .env
  ```
  - If using Local
    ```diff
    - WEBPACK_MANIFEST_PUBLIC_PATH=/
    - # WEBPACK_MANIFEST_PUBLIC_PATH=/wp-content/themes/mpa-boilerplate/
    + WEBPACK_MANIFEST_PUBLIC_PATH=/wp-content/themes/mpa-boilerplate/

      ## Browsersync options
      WEBPACK_BROWSER_SYNC_HOST=localhost
      WEBPACK_BROWSER_SYNC_PORT=3000
    - # WEBPACK_BROWSER_SYNC_PROXY=http://127.0.0.1:8000
    - # WEBPACK_BROWSER_SYNC_HTTPS_CERT=/path/to/self-signed.crt
    - # WEBPACK_BROWSER_SYNC_HTTPS_KEY=/path/to/self-signed.key
    + WEBPACK_BROWSER_SYNC_PROXY=https://sitename.dev
    + WEBPACK_BROWSER_SYNC_HTTPS_CERT=/path/to/self-signed.crt
    + WEBPACK_BROWSER_SYNC_HTTPS_KEY=/path/to/self-signed.key
    ```
  - If using Docker
    ```diff
    - WEBPACK_MANIFEST_PUBLIC_PATH=/
    - # WEBPACK_MANIFEST_PUBLIC_PATH=/wp-content/themes/mpa-boilerplate/
    + WEBPACK_MANIFEST_PUBLIC_PATH=/wp-content/themes/mpa-boilerplate/

      ## Browsersync options
      WEBPACK_BROWSER_SYNC_HOST=localhost
      WEBPACK_BROWSER_SYNC_PORT=3000
    - # WEBPACK_BROWSER_SYNC_PROXY=http://127.0.0.1:8000
    + WEBPACK_BROWSER_SYNC_PROXY=http://127.0.0.1:8000
    ```
- Install dependencies
  ```bash
  npm i
  ```
- Output files to dist/
  ```bash
  npm run build
  ```
- Construct and start WordPress
  - If using Local
    - _[Local]_ Update domain suffix [to avoid slow response](https://community.localwp.com/t/local-by-flywheel-mac-very-slow/6135)
      - Set "Preferences > NEW SITE DEFAULTS > Domain Suffix" to .dev
    - _[Local]_ Set up new site
    - _[Local]_ Enable SSL
      - Click "TRUST" in dashboard
    - Create symbolic link pointing to dist/
      ```bash
      ln -s /path/to/mpa-boilerplate/dist /path/to/Local\ Sites/sitename/app/public/wp-content/themes/mpa-boilerplate
      ```
  - If using Docker
    - Create docker-compose.yml, and edit it
      ```bash
      touch docker-compose.yml
      vi docker-compose.yml
      ```
      - Copy, and paste docker-compose.yml in [this example](https://docs.docker.com/samples/wordpress/#define-the-project)
        ```diff
        + version: "3.9"
        +
        + services:
        +   db: [...]
        +   wordpress: [...]
        +
        + volumes: [...]
        ```
      - Update volumes option of WordPress service
        ```diff
          volumes:
            - wordpress_data:/var/www/html
        +   - ./dist:/var/www/html/wp-content/themes/mpa-boilerplate
        ```
    - Start WordPress
      ```bash
      docker-compose up
      ```
- _[Browser]_ Open WordPress and activate MPA Boilerplate theme
  - If using Local
    - Open https://sitename.dev/wp-admin/themes.php
  - If using Docker
    - Open http://127.0.0.1:8000/wp-admin/themes.php

## 3. Develop
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Start WordPress
  - If using Local
    - _[Local]_ Start local site
  - If using Docker
    ```bash
    docker-compose up
    ```
- Start development server
  ```bash
  npm run dev
  ```
- _[Browser]_ Open site
  - If using Local
    - Open https://localhost:3000
  - If using Docker
    - Open http://localhost:3000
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
  cp public/index.php public/page-new.php
  cp src/assets/styles/index.css src/assets/styles/page-new.css
  cp src/assets/scripts/index.ts src/assets/scripts/page-new.ts
  ```
- Edit new template
  ```bash
  vi public/page-new.php
  ```
  - Update link tag
    ```diff
    - <link href="<?= $_('assets/styles/index.css') ?>" rel="stylesheet" />
    + <link href="<?= $_('assets/styles/page-new.css') ?>" rel="stylesheet" />
    ```
  - Update script tag
    ```diff
    - <script src="<?= $_('assets/scripts/index.js') ?>"></script>
    + <script src="<?= $_('assets/scripts/page-new.js') ?>"></script>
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
    +   'assets/scripts/page-new': path.resolve(
    +     __dirname,
    +     `${process.env.WEBPACK_SRC_RELATIVE_PATH}/assets/scripts/page-new.ts` // or .js
    +   ),
    +   'assets/styles/page-new': path.resolve(
    +     __dirname,
    +     `${process.env.WEBPACK_SRC_RELATIVE_PATH}/assets/styles/page-new.css` // or .scss
        )
      },
    ```