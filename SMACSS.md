## General Guidelines: 

Styling should progress from broadest to most specific 

base.css should contain any general styling on top of what is provided by a reset.css or normalize.css file (these files will be discussed in further detail in lecture) 

Apply to elements such as body and main 

Examples include styling of overall font and background color 

Applies to all the pages.  

All elements are influenced constantly (as in, if some elements are box elements and some are inline elements, it doesn’t deserve to be in base.)  

Should be in the base.css if the webpage is changed to a christmas theme, for example, and nothing needs to be changed in base.css. 

H1 doesn’t belong in here; it’s the really default fonts, so when everything breaks the default is reverted to.  

* {box-sizing: border-box;} belongs in the base.css file.  

## layout.css should contain general positioning on the page 

Apply to elements such as header, footer, nav, aside 

Classes and IDs can be included here 

It’s built based on our wireframes. It’s all about how things are layed out on the page.  

Body { width: 600px }  

## modules.css should contain smaller components on the page 

Apply to elements such as list items, individual images, specific paragraphs 

Classes and descendant selectors should primarily be included here 

Colors and backgrounds, text decorations, bullet points, padding all goes in modules (everything left over from base and layout).  

## Modules takes care of everthing that’s fun and artsy.  

state.css should contain any styling that changes upon user interaction or state change 

Apply to hover state, before or after clicking on a link, focus and blur effects 

Pseudo-classes and pseudo-elements should be included here 

## theme.css should contain small changes on top of all other normal styling 

Applying temporary changes, such as a holiday theme 