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
    + WEBPACK_BROWSER_SYNC_PROXY=http://127.0.0.1:10001
    ```
    - Port number can be checked in Local dashboard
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
    - _[Local]_ Set router mode to localhost
      - Select in "Preferences > ADVANCED > Router Mode" and click "Apply"
    - _[Local]_ Set up new site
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
    - Open http://127.0.0.1:10001/wp-admin/themes.php
      - Port number can be checked in Local dashboard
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

## To manage wp-content/ in this boilerplate
- Move to project root
  ```bash
  cd /path/to/mpa-boilerplate/
  ```
- Reproduce wp-content structure in public/
  ```bash
  mkdir public/languages public/plugins public/themes public/themes/mpa-boilerplate public/upgrade public/uploads
  mv public/functions.php public/index.php public/screenshot.png public/style.css public/themes/mpa-boilerplate
  touch index.php
  ```
- Update path link
  - If using Local
    ```bash
    ln -s dist /path/to/Local\ Sites/sitename/app/public/wp-content
    ```
  - If using Docker
    ```bash
    vi docker-compose.yml
    ```
    - Update volumes option of WordPress service
      ```diff
        volumes:
          - wordpress_data:/var/www/html
      -   - ./dist:/var/www/html/wp-content/themes/mpa-boilerplate
      +   - ./dist:/var/www/html/wp-content
      ```
- Edit .env
  ```bash
  vi .env
  ```
  - Update WEBPACK_MANIFEST_PUBLIC_PATH variable
    ```diff
    - WEBPACK_MANIFEST_PUBLIC_PATH=/wp-content/themes/mpa-boilerplate/
    + WEBPACK_MANIFEST_PUBLIC_PATH=/wp-content/
    ```