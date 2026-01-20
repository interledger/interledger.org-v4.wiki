## Basics

* When translating a piece of content, add in the language abbreviation to that content title. This applies for all content except for pages and articles that use the content title directly, in which case translate the entire title. For example `Text block - Intro` should have the name `Text block - ES intro` for a Spanish translation. This is to make it easier to identify which content item is for which language.

## What requires translation

* Page titles
* SEO blurbs
* Image alt text attributes
* Menus
* Footers
* Links in some circumstances (in cases where a node isn't being referenced and rather a relative url)
* Text that is contained within images (diagrams for instance)
* Interface text
* Forms
* Error messages
* Metadata
* Dates
* Taxonomy terms
* Custom blocks
* Views

Note: The current decision is not to translate data-umami-event attributes. So they remain the same across EN and ES pages.

## Handling URL aliases

### Language-neutral URL aliases (English-only content)

If a piece of content exists **only in English**, its URL alias **must be set as language-neutral**.

Why this matters:

* A language-neutral alias allows Drupal to correctly prefix the URL when viewed in another language.
* For example:
    * Alias set as language-neutral:
    /about-us → /es/about-us
    * Alias set as English-only:
    /about-us → /es/node/125 ❌

The second case breaks expectations and often causes navigation issues.

**Navigation example:**

If you view a Summit page that exists only in English and then switch to Spanish:

* With a language-neutral alias, the URL becomes /es/summit/... and Drupal can resolve the correct Summit navigation.
* With an English-only alias, Drupal falls back to /es/node/..., which can cause the page to display the Foundation menu instead of the Summit menu.

In short: language-neutral aliases preserve correct URL structure and navigation behaviour across languages.

### When to use language-specific URL aliases (when Spanish content is added later)

You should **use language-specific aliases only when the translated content is ready and published**.

Typical case:

* English page: /about-us
* Spanish translation: /es/sobre-nosotros

In this situation:

* The English alias is set to English
* The Spanish alias is set to Spanish
* Drupal will automatically handle language switching correctly

Note: When updating a Spanish URL, it creates the URL based on the title, so the link will also be Spanish (e.g. /es/sobre-nosotros
). This means the /es/about-us link will now be broken, so we also need to add a redirect to protect any traffic to that link. 

### When English and Spanish content are published together

If English and Spanish versions are created and published at the same time, we can:

* Create language-specific aliases from the start
* Skip the language-neutral phase entirely
* Avoid the need for redirects later

This is the cleanest scenario, but it’s not always possible in practice.

### Pathauto updates

Pathauto now automatically creates a URL alias on a per language basis. So for all summit and foundation pages, the automated URL alias feature should work best. However, for hackathon pages, or any pages with specific nested URL structures, this would need to be handled manually. 