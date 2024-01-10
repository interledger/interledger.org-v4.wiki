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

## 