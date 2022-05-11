# Nuxt

Project QA board: https://trello.com/b/O76obSoL/susan-david-dev
Repo: https://github.com/feemcgill/susan-david

### Setup
- clone repo
- install `npm i`
- create .env file (instructions in the comments below)
- run `npm run dev` to start up the local dev environment.

### Workflow
- Clone the `main` branch and create a `dixit` branch. Commit your changes to `dixit`. Submit a PR with your changes into the `main` branch. This site is not yet launched so its ok to PR directly into `main`.
- See your list of tasks in the 'Dixit Todo' column of the Project QA Board. 
    - Feel free to communicate any issues, questions or comments on the specific ToDo cards.

### Editing CMS
- WP credentials below in comments. 
- Since this is a headless system and frontend will be a static site, a build needs to be run to deploy latest CMS changes to production / staging. There is a 'Deploy Website' button on the top toolbar in Wordpress which will trigger a build. This is not necessary for local dev however.

### Nuxt Projects
- This is a Nuxt.js project with a headless Wordpress backend.
- Files within the `pages` folder automatically get routes and rendered as pages.
- Pages may contain components from the `components` folder
- Both pages and components are written in .vue files: html, js and scss are contained within these files
- Global scss for the project is located here: `assets/styles/global.scss`
- We are using `styleResources` which make SCSS variables and mixins available to components and pages. The following files contain these global vars and mixins. These resources are found here: `assets/styles/resources/`
- Non-CMS Image assets belong in the `static` folder
- See nuxt.js documentation if you have any further issues and I am not available 

### Responsive 
- We use a 'breakpoint' mixin to handle responsive SCSS rules, these rules will be nested within a selector's default rule. See the various breakpoint mixin variables and options here: `assets/styles/resources/_mixins.scss`
- In the example below we will set `.element`'s default font size to 20px and reduce it to 10px for small screens:


```
.element {
  font-size: 20px;
  @include breakpoint(small) {
    font-size: 10px;
  }
}
```

