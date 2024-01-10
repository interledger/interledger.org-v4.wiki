## Installed contrib modules (please update this when you make changes to the site)

- admin_toolbar: because the default UX for admin toolbar is not that great
- conditional_fields: to show/hide the relevant fields for our different Hero component types
- ds: for more granular control over individual fields for content type
    - needs a patch: https://www.drupal.org/project/ds/issues/3091319
- entity_block: to allow us to use nodes and blocks in the Layout Builder
- feeds: to pull data from an external API
- feeds_ex: to provide parsers for JSON and XML
- honeypot: basic spam prevention module for the contact webform
- layout_builder_admin_theme: to force the Layout Builder to use the admin theme
- metatag: to automatically provide structured metadata, aka "meta tags", about a website, for SEO purposes
- paragraphs: to allow combining of individual fields such that each combined field can be repeated based on the cardinality specified on the wrapper (used for FAQ, social media link, hero gradient)
- pathauto: to generate pretty slugs automatically
- svg_image_field: to support SVG images
- token: to know what template variables are available to us for use in fields
- webform: to build the "Contact us" form
- weight: to allow non-chronological sorting of list items

## Content creation quirks (why did you build it this way?)

### Use of Layout Builder

- Layout builder is an out-of-the-box Drupal 10 functionality
- It allows single column and multi-column layout, with a drag-and-drop interface for various content blocks
- Fits our requirements to be able to build up a page by putting together different components

### Existence of spacer block

- Instead of building spacing into each component themselves, a discrete spacer block was created solely for use in the Layout Builder
- This is because there is different nesting of markup depending on whether blocks are placed in the same section or separated by different sections
- Providing the spacer block ensures a more consistent way of handling spacing between components

## Accessibility guidance

### Site navigation

- https://www.w3.org/WAI/tutorials/menus/flyout/#flyoutnavkbfixed
- https://www.drupal.org/project/olivero/issues/3153796

### Footer icon links

- https://www.smashingmagazine.com/2021/05/accessible-svg-patterns-comparison/
    
    ```html
    <svg role="img" ...><title>What does the fox say?</title>
       [design code]
    </svg>
    ```

## Known Issues/Blockers

### Contextual filters in Layout Builder

- Cannot get this to work 乁⁠(⁠ ⁠•⁠_⁠•⁠ ⁠)⁠ㄏ
- https://drupal.stackexchange.com/questions/317677/expose-taxonomy-term-contextual-filter-in-layout-builder/

### Webform installation problem on php8.3.0

- https://www.drupal.org/project/webform/issues/3404277
- May need to stick with php8.2 until this gets resolved

### Admin toolbar subtree issues (not blocker just annoying)

- https://www.drupal.org/project/drupal/issues/3130197
- https://www.drupal.org/project/drupal/issues/3402656

### Permissions issue when updating Drupal core (sometimes)

- https://www.drupal.org/project/drupal/issues/3091285
- https://tinamrak.com/blog/could-not-delete-defaultservicesyml-error-solved

## Random notes

- Add page title to body class, downside, if the page title is long, you get a ridiculous class name
    
    ```php
    /**
     * Adds page title to body class
     */
    function interledger_preprocess_html(&$variables) {
      $request = \Drupal::request();
      $route_match = \Drupal::routeMatch();
      $title = \Drupal::service('title_resolver')->getTitle($request, $route_match->getRouteObject());
    
      $css_title = \Drupal\Component\Utility\Html::cleanCssIdentifier($title);
      $variables['attributes']['class'][] = strtolower($css_title);
    }
    ```