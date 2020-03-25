## Extending and Including styles from main theme

The gutenberg styles by default work separate from the theme styles of your project.

Add a SCSS/LESS file to your theme.

And hook the styles from your theme to the classes used by gutenberg.
To have your styles work with the gutenberg styles.

Base sample for some theme specific styles.

```scss
// File: _gutenberg-extend.scss
// Extend the gutenberg classes with the core styles

// button (action)
.wp-block-button__link,
a.wp-block-file__button,
.wp-block-file__button,
.kt-button {
    @include lib-button();
    @include lib-button-primary();
}

.wp-block-group.has-background {
    padding: 1.5rem;
}

.has-primary-background-color {
    background-color: $color-theme;
    color: $color-on-theme;
}

.has-accent-background-color {
    background-color: $color-accent;
    color: $color-on-accent;
}
```

## SCSS

If your project is using the scss version.
Via e.g. [SnowdogApps/magento2-frontools](https://github.com/SnowdogApps/magento2-frontools)

Copy the files from the module to your theme via;

```bash
mkdir -p app/design/frontend/<VENDOR>/<THEME>/Mooore_WordpressIntegrationCms
cp -r vendor/mooore/magento2-module-wordpress-integration-cms/view/frontend/styles/ app/design/frontend/<VENDOR>/<THEME>/Mooore_WordpressIntegrationCms/styles
```

Remove the `gutenberg.scss` file
And copy the `gutenberg.scss.sample` to your theme styles folder with the name `gutenberg.scss`.

Add the layout `cms_wp_content.xml` to your theme override version and add the follwing code.

```xml
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <head>
        <remove src="Mooore_WordpressIntegrationCms::css/gutenberg.css" />
        <!-- Load SCSS version -->
        <css src="css/gutenberg.css" />
    </head>
</page>
```

## LESS (Magento)

The LESS version is not available via the traditional options, as we feel you must not load the styles on all pages.

If you feel the need to use it directly in your theme, import the css file.

_We are working on a LESS version._
