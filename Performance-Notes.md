## Motivation
Acropuncture (a portmanteau of acronym & puncture) is a tool for bring clarity to the world of abbreviation-based obfuscation. The first edition covers acronyms from the healthcare space. The dataset was collected by Alex Rich, and he built the original prototype as well.

## Problem Statement
The original web application used 3rd party javascript libraries running on a free heroku instance. The application accesses and makes searchable a table of ~9000 3-column rows. It took anywhere from **4 to 12** seconds to load, depending on if the page had been accessed recently (to warm up the Heroku cache). Notably, it used Tabletop.js to request a JSON object from the Google spreadsheet, and Bootstrap Jquery Datatables to handle data display, search, and sorting. These are good prototyping tools to use, but it is possible to improve performance by making some additional optimizations.

## Results for AcropunctureV2

Page loads in under **0.37** seconds, while preserving all the functionality of the original application.

## Strategies for Optimization Used

- Serve a flat file (`index.html`) instead of using a scripting language on the backend from Github Pages
- Eliminate dependency on `Tabletop.js` by injecting data into the flat file ONCE per site-deploy, as opposed to once per client-visit, with the help of `pug` templating language
- Inject data into script tag to prevent DOM from being blocked
- Eliminate dependency on Bootstrap Datatables
  - Use `List.js` to restore search, filter, and sort functionality
  - Use vanillaJS to update # of results value rather than using a framework (JQuery, Knockout)
- Inline all styles into page head
- Concatenate and minify javascript into 1 `app.js` file (might be even faster if this code were inlined).
- Originally considered using `Clusterize.js`, but decided against it because it meant losing the Search functionality. 
- Avoid adding pictures/fonts that don't augment data searching functionality

## Roadmap
- Minify and optimize the inlined css
- Automatically monitor google spreadsheet and trigger `gh-pages` rebuild when data is updated.
- Allow users to update entries outside of the google spreadsheet environment
- Domain-specific functions and visualizations

