# Plan outlining

## Phase 0 - Get it rolling
1. Update the variables file with all the defaults Fabi picked, include it in the main app and in the styleguide.
2. Start working on the styleguide as outlined [here](https://github.com/resmio/elzar/wiki/Master-plan-for-the-resmio-styleguide) once step 3 in done we include both css in the Main App.
3. We continue working on step 4 of the master plan and start including those new elements in the app.

## Phase 1 - A little housecleaning
Optimize selectors and reduce redundancy in the main app by:
  1. Have the shortest selectors chains possible (no nested classes)
  2. Eliminate qualified selectors
  3. Eliminate the middleman
  ```
   .widget li a    ---> BAD
   .widget a       ---> BETTER
   .widget-anchor  ---> BEST
  ```
  4. Eliminate `!important` rules
  5. Leverage the cascade with inheritance (set global properties on top elements)

We have to approaches than we can take:
  1. Identify the problem points in the web app, see if we can create a component out of the element with the code smell and do it in the style guide. Then apply the new classes to the app.html, and delete the problematic code from the app css.
  2. Do it directly in the app css

Not sure about how to do it, with step 1 one person can extract the element and front end people can work with it in the style guide. With step 2 everyone should do it in the app, but maybe it's easier to detect if we are breaking something

## Phase 2 - Deep cleaning
1. Eliminate inline styles and decrease the use of `<span>`
2. Eliminate styles that rely on qualifiers high in the DOM
3. Create preliminary portable styles:
    1. Typographic classes for the headers instead of relying on the h html elements
    2. Surgical layout helpers(standalone classes that provide either padding or margin)
4. Detect bad use of the Bootstrap grid and fix it
5. Make grid and images fluid in the places where they aren't

## Phase 3 - React
1. Continue modularizing page elements and start writing react components for it
2. Start porting the style guide to a React components style guide similar to [materialUI](http://material-ui.com/)
