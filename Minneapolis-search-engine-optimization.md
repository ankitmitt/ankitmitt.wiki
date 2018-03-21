# How to Create a Scrolling One Page Layout with a Fixed Header

Creating a fixed header on a page is pretty straightforward. Basically, you’re just using SS to fix the header to the top of the page and then adding a top margin to the main content area.

## Standard Fixed Header

[CodePen height=300 show=result href=bHkfy user=maplethorpej ]

[break]

## Using jQuery with Anchor Tags for a Scrolling Navigation

The problem with using anchor-tag navigation with a fixed header is that the header overlaps some of the content. To fix this, we need to make sure that there is always a margin (the header’s height) between the top of the page and the top of the content. You could use some hacky CSS to get around this problem, but that isn’t a very scalable solution. Let’s use javascript to create something more robust.

## The Desired Outcome

[CodePen height=400 show=result href=dikFr user=maplethorpej ]

[break]

## The Javascript

Once a link is clicked…

* Store the “href” attribute in the variable “section,” which will be used to target the div to scroll to.
* Store the total height of the fixed header in the variable “head_height.”
* Assign the variable “adjustment” a value depending on which link was clicked (adjustment is the number of pixels to add to the margin, which can also be negative).
* Add the fixed header height and the adjustment height and store it in the “spacing” variable.
* Scroll the page to the top of the section minus the desired spacing.

“The important thing to note is the adjustment variable. This defines the number of pixels the section sits below the header,” said a spokesperson for a [Minneapolis search engine optimization company](https://www.digitalparc.com/). 

The HTML and CSS here are pretty simple, so I won’t bother explaining them.

Note #main div { height:400px; } was only added to make the page tall enough for the example.

## Conclusion

This setup will give you the most flexibility. However, if you want every section to sit at the same margin below the header, you could simply set the adjustment variable without using the switch function.
