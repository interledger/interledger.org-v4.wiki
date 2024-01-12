*Please update this if you introduce a new quirk. This will help future site maintainers figure out how things work, or refactor things as Drupal and its modules continue to evolve.*

## Use of Layout Builder

- Layout builder is an out-of-the-box Drupal 10 functionality
- It allows single column and multi-column layout, with a drag-and-drop interface for various content blocks
- Fits our requirements to be able to build up a page by putting together different components

## Existence of spacer block

- Instead of building spacing into each component themselves, a discrete spacer block was created solely for use in the Layout Builder
- This is because there is different nesting of markup depending on whether blocks are placed in the same section or separated by different sections
- Providing the spacer block ensures a more consistent way of handling spacing between components