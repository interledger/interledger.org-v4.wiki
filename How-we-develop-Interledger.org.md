## General Drupal site-building philosophy

- Rather than writing a custom module, investigate if there is already a tested and maintained contrib module
    - When installing a new module, check that it is actively maintained (issues being raised but also being fixed)
- If a module doesn’t fit the site, remove all traces of it completely
- Rather than configuring field markup from Drupal itself, we will utilise the Twig templating override system because this allows for the most granular level of customisation of fields
    - Allows us to have as flat an HTML structure as possible, introducing nesting for styling purposes only when necessary
    - Allows us to improve SEO via structured data in the markup, see:
        - https://developers.google.com/search/docs/appearance/structured-data/article
        - https://developers.google.com/search/docs/appearance/structured-data/faqpage
- In production, double check the file and folder permissions: https://www.drupal.org/docs/administering-a-drupal-site/security-in-drupal/securing-file-permissions-and-ownership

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

## How the Sessionize import works

- JSON data from Sessionize is pulled in using the Feeds module (Feeds Extensible Parsers is required to handle JSON)
- Configure the module at `admin/structure/feeds`
- To set up a new feed, first create the content type that the feed will populate, e.g. if pulling from an API that provides speaker information, you might want to create a *Speaker* content type
    - Create fields to match up with the keys provided from the JSON API
    - The complicated bit is the mapping of fields (Feeds uses JSONPath, so you can use a tool like https://jsonpath.com/ to validate the query)
        - If we want to map an array to a multi-value field, the query looks like `sessions[*].id`, and this value is configured in `/admin/structure/feeds/manage/FEED_NAME/sources`
- For long fields, we are handling line breaks with the `nl2br` filter, specifically for the talk description field, this is used in the full view talk template
- For more in-depth notes, see https://chenhuijing.com/blog/pulling-content-from-external-api-into-drupal-10
- Reference: https://drupalsun.com/2020/02/28/drupal-8-feeds-import-external-json-api

## Site building reminders (maintenance)

### Applying patches in Drupal 10

- https://www.drupal.org/docs/develop/using-composer/manage-dependencies#patches
    - As of 28 Nov 2023, version 2 does not apply core patches correctly
    - Remember to use `composer require cweagans/composer-patches:~1.0 --update-with-dependencies` as advised by the docs for now

### Site navigation sub-menu behaviour

- If adding a child link to a top-level menu item for the first time, check that the “Show as expanded” is checked, this will add the corresponding CSS class to the menu item such that the dropdown functionality works as intended (otherwise it will just link directly to whatever the href on the link is)

### Twig templating complications =_=

- If your image files are managed using the Media module:
    
    ```php
    {% set svgUrl = file_url(content.field_text_block_image[0]['#media'].field_media_svg.entity.uri.value) %}
    {% set svgAlt = content.field_text_block_image[0]['#media'].field_media_svg.alt %}
    {% set imageUrl = file_url(content.field_text_block_image[0]['#media'].field_media_image.entity.uri.value) %}
    {% set imageAlt = content.field_text_block_image[0]['#media'].field_media_image.alt %}
    
    {% if svgUrl|default(null) %}
    <img src="{{ svgUrl }}" alt="{{ svgAlt }}">
    {% elseif imageUrl|default(null) %}
    <img src="{{ imageUrl }}" alt="{{ imageAlt }}">
    {% endif %}
    ```
    
- For templates using Display Suite (e.g. ds-reset--node-article-teaser.html.twig):
    
    ```php
    {% set svgUrl = file_url(content.field_feature_image['#items'].entity.field_media_svg.entity.uri.value) %}
    {% set svgAlt = content.field_feature_image['#items'].entity.field_media_svg.alt %}
    {% set imageUrl = file_url(content.field_feature_image['#items'].entity.field_media_image.entity.uri.value) %}
    {% set imageAlt = content.field_feature_image['#items'].entity.field_media_image.alt %}
    
    {% if svgUrl|default(null) %}
    <img src="{{ svgUrl }}" alt="{{ svgAlt }}">
    {% elseif imageUrl|default(null) %}
    <img src="{{ imageUrl }}" alt="{{ imageAlt }}">
    {% endif %}
    ```
    
- If you want the markup to contain field formatting choices made from the *Manage display* interface, then you’ll have to use `{{ content.FIELD_NAME.ETC }}`, but note that there will be a wrapping `<div>` around the field
- If you just want the pure value, then you’ll want to use `{{ node.FIELD_NAME.0.value|raw }}` but occasionally you’ll have to format the field in the template yourself (like dates)

### Content type layout differences

- In general, nodes will use only a single view mode, with the layout set to *None*
- An additional view mode for nodes that use view displays will be *Teaser*
- When layout is set to *None*, we are unable to control the visibility of the node title, so if the title is required to be rendered, we will use the Display Suite provided *Reset* layout, which exposes more fields for rendering.
    - Use the *No classes* option under Entity classes, because our custom templates do not render any programmatic classes anyway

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