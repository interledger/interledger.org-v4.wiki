## Updating core and modules in Drupal 10

- https://www.drupal.org/docs/updating-drupal/updating-modules-and-themes-using-composer
    
    ```bash
    composer update "drupal/*" --with-all-dependencies
    vendor/bin/drush updatedb
    vendor/bin/drush cache:rebuild
    ```

## Applying patches in Drupal 10

- https://www.drupal.org/docs/develop/using-composer/manage-dependencies#patches
    - As of 28 Nov 2023, version 2 does not apply core patches correctly
    - Remember to use `composer require cweagans/composer-patches:~1.0 --update-with-dependencies` as advised by the docs for now

## Site navigation sub-menu behaviour

- If adding a child link to a top-level menu item for the first time, check that the “Show as expanded” is checked, this will add the corresponding CSS class to the menu item such that the dropdown functionality works as intended (otherwise it will just link directly to whatever the href on the link is)

## Twig templating complications =_=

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

## Content type layout differences

- In general, nodes will use only a single view mode, with the layout set to *None*
- An additional view mode for nodes that use view displays will be *Teaser*
- When layout is set to *None*, we are unable to control the visibility of the node title, so if the title is required to be rendered, we will use the Display Suite provided *Reset* layout, which exposes more fields for rendering.
    - Use the *No classes* option under Entity classes, because our custom templates do not render any programmatic classes anyway

## Creating multi-value fields with Paragraphs

- We use the Paragraphs module to create multi-value fields with unlimited cardinality, e.g. the FAQ field, the Gradient field (for hero banners) etc.
- Go to `/admin/structure/paragraphs_type` to add a new paragraph type
    - Add a title and a good description explaining what the field is for (see existing descriptions as a reference)
- Create new fields as required and save
- Go to the content type that needs to use this new multi-value field, at the add field interface, select Paragraph as the field type
    - Fill in the field information, then select the specific Paragraph type that you created previously
