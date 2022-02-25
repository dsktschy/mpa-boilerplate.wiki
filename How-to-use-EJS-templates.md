# How to use EJS templates

## Select CSS preprocessor
- PostCSS(Tailwind)
  - Use main branch
- SCSS
  - Use scss branch

## Copy this repository
- If using GitHub
  - Click "Use this template" link to create new repository
  - Click "Code" and clone new repository
- If using Other (GitLab, Bitbucket, CodeCommit, etc.)
  - Click "Code" > "Download ZIP" link
  - Push it your Git repository

## Setup
- Duplicate .env-sample
- Rename new .env-sample to .env
- Run following command
```bash
npm i
```

## Develop
- Run following command
```bash
npm run dev
```
- Open [http://localhost:3000](http://localhost:3000)
- Edit src/ and public/

## Output production files
- Run following command
```bash
npm run build
```
- Production files are output to dist/

## Increase pages
- Create new page template in src/templates/
- Edit webpack.config.js
  - Add new script entry and style entry to entry option
  - Add new HtmlWebpackPlugin setting to plugins option

## Include partial templates
- Consider using Next or Nuxt
- Search reliable loader for EJS
  - HtmlWebpackPlugin is standard plugin to handle templates, but it does not provide inlucde feature