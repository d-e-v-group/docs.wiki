```html
<div class="page-home">
  <div class="page-container">
   <section class="hero">
     <div class="wrapper">
       <h1>{{page_title}}</h1>
       <a href="#" class="button">{{button_text}}</a>
     </div>
   </section>
   <section class="top-section">
     <div class="wysiwyg">
      {{page_content}}
     </div>
   </section>
  </div>
</div>
```

```scss
.page-home {
  /* .page-content is a global helper class */
  .hero {
    .wrapper {
      position: relative;
      display: flex;
      width: 100%;
      /* breakpoint is a global mixin */
      @include breakpoint(small) {
        display: block;
      }
      h1 {
        color: red;
        @include breakpoint(small) {
          color: blue;
        }
      }
    }
  }
  .top-section {
    /* .wysiwyg is a global helper class */
  }
}
```

## Styling approach
- Flexible w approach
- Helper classes
- Sematntic 
- important


- CSS margin bottom
- CSS media queries within rules