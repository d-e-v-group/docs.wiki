# Nuxt

## Setup / Workflow
- clone repo
- install `npm i`
- create .env file (instructions in the comments below)
- run `npm run dev` to start up the local dev environment.
- Its good practice to periodically run `npm run generate` and view the console output to see if there are any build errors that might need to be adjusted. This type of error might not present itself during dev. 

## Nuxt Project Overview
- We generally use Nuxt for static sites. Target set in `nuxt.config.js` will be set to `static`
- Files within the `pages` folder automatically get routes and rendered as pages.
- Pages may contain components from the `components` folder
- Both pages and components are written in .vue files: html, js and scss are contained within these files
- Global scss for the project is located here: `assets/styles/global.scss`
- We are using `styleResources` which make SCSS variables and mixins available to components and pages. The following files contain these global vars and mixins. These resources are found here: `assets/styles/resources/` and are made available to the project via `nuxt.config.js`
    - Do not add any specific css rules to these files. Only variables and mixins. Any and all specific css rules will be rendered in every component and will bloat the compiled code.
- Non-CMS Image assets, fonts and other static assets belong in the `static` folder. They can be accessed in the code as if they are located in the site root. 
- See nuxt.js documentation: [https://nuxtjs.org/docs/get-started/installation](https://nuxtjs.org/docs/get-started/installation)


## Connecting to and Deploying from Wordpress CMS
- Most of our Nuxt projects have a headless Wordpress CMS. Since this is a headless system and frontend will be a static site, a build needs to be run to deploy latest CMS changes to production / staging. There is a 'Deploy Website' button on the top toolbar in Wordpress which will trigger a build. This is not necessary for local dev however.
- Create a `.env` file with a variable for the graphql endpoint. Should be something like this:
```
WP_GRAPHQL_ENDPOINT=https://PROJECT-URL.com/graphql
```

## GraphQL
- We use `nuxt-graphql-request` to handle our GraphQL connection. 
- Common / reusable .gql snippets can be found here: `gql/common.js` and used in your code as a template literal expression.
- We use the following pattern to get the data for our page, and parse the data correctly if its a page preview.
    - Previews only work if the following are configured correctly
        - Both frontend and backend are on the same domain.
        - `nuxt.config.js` is configured to send credentials.
        - WPGraphQL CORS plugin is configured on the CMS 
```javascript
// gql_content is the gql content we need for this page
const gql_content = `
  id
  slug
  title
  content
`
// ...
export default {
  async asyncData({ $graphql, route }) {
    const query = gql`
      query MyQuery {
        page(id: "about", idType: URI, asPreview: true) {
          ${gql_content}
          preview {
            node {
              ${gql_content}
            }
          }  
        }
      }
    `;
    let { page } = await $graphql.default.request(query);
    if (route.query && route.query.preview && page.preview) {
      page = page.preview.node;
    }
    return { page };
  },
}
```
## Useful Components
- Checkout `components/Link.vue` and `components/FadeImage.vue` use these when you can.
## SEO 
- Some projects we use the Yoast SEO plugin to edit metadata, on others we create our own using ACF. 
- We use Nuxt's `head` property, and do some data wrangling in our `plugins/meta.js` plugin. 
## Responsive 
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

