## General Drupal site-building philosophy

- Rather than writing a custom module, investigate if there is already a tested and maintained contrib module
    - When installing a new module, check that it is actively maintained (issues being raised but also being fixed)
- If a module doesn’t fit the site, remove all traces of it completely
- Rather than configuring field markup from Drupal itself, we will utilise the Twig templating override system because this allows for the most granular level of customisation of fields
    - Allows us to have as flat an HTML structure as possible, introducing nesting for styling purposes only when necessary
    - Allows us to improve SEO via structured data in the markup, see:
        - https://developers.google.com/search/docs/appearance/structured-data/article
        - https://developers.google.com/search/docs/appearance/structured-data/faqpage
    - This is the reason why we have a very large number of template files in the theme, but based on the naming convention you can see what these template files are for
        - A significant number of those template files are simply for stripping extra wrapper `div`s from fields
        - Do refer to the existing template files for reference if you are unsure how to proceed
        - For local development, do turn on twig development mode in `admin/config/development/settings` so you can see what templates are being used on the page
- Always check the Status Report and resolve any errors, assess if the effort needed to resolve warnings are commensurate to the impact of resolution
    - See [[Media module warning (not blocker just annoying)](https://www.notion.so/Media-module-warning-not-blocker-just-annoying-655ba9519dc740e4a8f68afca7566e70?pvs=21)](https://www.notion.so/Media-module-warning-not-blocker-just-annoying-655ba9519dc740e4a8f68afca7566e70?pvs=21)
- In production, double check the file and folder permissions: https://www.drupal.org/docs/administering-a-drupal-site/security-in-drupal/securing-file-permissions-and-ownership

## What to do when a new feature is requested?

- Fully understand the reasoning behind this new feature, ask questions about why it is necessary, especially if the request comes as a solution instead of a problem
- Tease out what the actual underlying problem is, then decide what the best course of action should be
- If the new feature requires additional capabilities beyond what the site is currently able to achieve, research if there are existing maintained contrib modules that can fulfil the requirement
- Only write custom code as a last resort

## Things to look out for during site maintenance

### Updating core and modules in Drupal 10

- https://www.drupal.org/docs/updating-drupal/updating-modules-and-themes-using-composer
    
    ```bash
    composer update "drupal/*" --with-all-dependencies
    vendor/bin/drush updatedb
    vendor/bin/drush cache:rebuild
    ```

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

### Creating multi-value fields with Paragraphs

- We use the Paragraphs module to create multi-value fields with unlimited cardinality, e.g. the FAQ field, the Gradient field (for hero banners) etc.
- Go to `/admin/structure/paragraphs_type` to add a new paragraph type
    - Add a title and a good description explaining what the field is for (see existing descriptions as a reference)
- Create new fields as required and save
- Go to the content type that needs to use this new multi-value field, at the add field interface, select Paragraph as the field type
    - Fill in the field information, then select the specific Paragraph type that you created previously

## How does the Sessionize import work?

- JSON data from Sessionize is pulled in using the Feeds module (Feeds Extensible Parsers is required to handle JSON)
- Configure the module at `admin/structure/feeds`
- To set up a new feed, first create the content type that the feed will populate, e.g. if pulling from an API that provides speaker information, you might want to create a *Speaker* content type
    - Create fields to match up with the keys provided from the JSON API
    - The complicated bit is the mapping of fields (Feeds uses JSONPath, so you can use a tool like https://jsonpath.com/ to validate the query)
        - If we want to map an array to a multi-value field, the query looks like `sessions[*].id`, and this value is configured in `/admin/structure/feeds/manage/FEED_NAME/sources`
- For long fields, we are handling line breaks with the `nl2br` filter, specifically for the talk description field, this is used in the full view talk template
- For more in-depth notes, see https://chenhuijing.com/blog/pulling-content-from-external-api-into-drupal-10
- Reference: https://drupalsun.com/2020/02/28/drupal-8-feeds-import-external-json-api