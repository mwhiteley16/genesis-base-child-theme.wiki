# Developer Notes

My Genesis Base Starter Theme is the base for all of my bespoke website builds. It uses git for version control.

## Table of Contents

### File Organization & Code Compiling

I use <a href="https://codekitapp.com/" target="_blank">CodeKit</a> to compile and compress SCSS into minified CSS and JS into combined and minified JS files. You are welcome to use other tools to compile code. Below is the file organization structure for reference.

**File Organization**

<pre>
|- assets/
|  |- css/ _____________________________________ # Concatenated and Minified CSS Output Files
|  |- images/ __________________________________ # Theme Images
|  |- js/
|    |- src/ ___________________________________ # Source JavaScript files
|    |- editor-min.js __________________________ # JS for customizing the block editor
|    |- main-js-min.js _________________________ # Contcatenated and Minified Primary JS File
|  |- scss/ ____________________________________ # See below for details
|- inc/
|    |- genesis.php _____________________________# Genesis Functions
|    |- gravityforms.php ________________________# Gravity Forms Functions
|    |- gutenberg.php ___________________________# Gutenberg Functions
|    |- wordpress.php ___________________________# WordPress Functions
|- sections/
|    |- footer.php _____________________________ # Footer
|    |- header.php _____________________________ # Header
|    |- loop-item.php __________________________ # Main Blog Loop Item
|    |- search-loop-item.php ___________________ # Search Results Loop Item
</pre>

**SCSS Structure**

Below is the file organization for the `scss`. Be sure to output any custom ACF blocks styles to the proper `css-output` folder, which you will target when you register the custom block. See my <a href="https://github.com/mwhiteley16/core-functionality" target="_blank">Core Functionality Plugin</a> for information on custom block registration.

<pre>
| scss/partials/
|-- admin/
|   | _admin-base.scss
|
|-- base/
|   | _buttons.scss              # button styles
|   | _headings.scss             # heading styles
|   ...
|
|-- blocks/
|---- core/   # modified core block styles
|     | _blocks-core-buttons.scss
|     | _blocks-core-columns.scss
|     ...
|---- css-output/   # CSS output files for custom ACF blocks (see instructions below)
|     | _blocks-max-width.css
|     ...
|
|  | _blocks-acf.scss           # core ACF block styles
|  | _blocks-base.scss          # base ACF blocks styles, use @import to pull in all partials from /core blocks folder
|  | _blocks-custom-block.scss  # custom block styles, this should be compiled to /css-output folder and targeting when creating acf block
|   ...
|
|-- forms/
|   | _forms_base.scss      # base form styles
|   | _forms_gravity.scss   # Gravity Forms styles, import other gravity form partials here
|   ...
|
|-- layouts/   # layout styles
|   | _blog.scss
|   | _ flickity.scss
|   ...
|   
|  | _admin.scss           # compiles all partials related to the WordPress admin area
|  | _editor-styles.scss   # compiles all partials specific to the block editor
|  | _main.scss            # compiles all partials for the primary stylesheet
|
</pre>
