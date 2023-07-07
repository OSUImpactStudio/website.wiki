## Pages
This page covers information about the files in this repo and how they are used on the website.

#### File structure

The file structure of the repo aims to follow the heirchy of the Impact Studio website. Each top-level folder represents a top-level menu bar option on the Impact Studio Webite (Excluding /Misc).

- /About
- /Community
- /Home
- /Innovator Corner
- /Misc
- /Portfolio
- global.css
- global.js
- README

The /Misc directory usually holds extra files representing pages that may be needed but not be directly accessible from the top level menu.

The global.css file stores the CSS that is used across **all** pages on the site, via the CSS injector offered by Drupal.
The global.js file stores any JavaScript code used across **all** pages on the site, via the JS injector offered by Drupal.

Generally, each `.html` file represents an single encapsulated custom element on a page.
Please reference the top-level README for a detailed breakdown of each subdirectory.
