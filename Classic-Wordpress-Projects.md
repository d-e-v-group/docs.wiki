
### setup
- Pull repo
- Setup WP locally
  - Newer repos will contain only the `/wp-content/plugins` and `/wp-content/themes` folders. You will need to download the latest WordPress and copy it into the root folder. `.gitignore` should be configured so that WP Core files cannot be committed. 
- Install local DB
  - A .sql export can be provided, or synched by using the `WP Migrate DB Pro` plugin.

### dev
- Js and css are compiled via gulp. The source files are located in `_src` and get compiled into the theme
- Configure `~/gulpfile.js` with the path to the theme: `var themePath = 'wp-content/themes/THEME_DIR'` 

```
npm i
gulp
```

### uploads
 Use this code in wp-config.php to get image assets from the production server.

```
add_filter('pre_option_upload_url_path', function ($upload_url_path) {
    return 'http://STAGING_SITE_URL/wp-content/uploads';
});

```

### ACF Json

### Custom Fields

### Post Types and Taxonomies