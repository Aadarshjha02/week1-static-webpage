# Week 1 Report: Wireframe to Static Web Page

**Name:** Aadarsh Rajesh Jha

## Objective
Convert a wireframe concept into a responsive static page using HTML and CSS.

## Wireframe used
    [ Logo                 Navigation ]
    [ Heading + button   |    Image   ]
    [ Card ]    [ Card ]    [ Card ]
    [ About                           ]
    [ Footer                          ]

## Design decisions
- Theme: a café landing page.
- Colours: dark green and light green, stored as CSS variables.
- Fonts: Georgia for headings, Segoe UI/Arial for body text.
- Semantic tags: header, nav, main, section, article, footer.

## Layout strategy
- Flexbox for the header and navigation.
- CSS Grid for the hero and menu cards.
- A shared `.wrap` class keeps content aligned.

## Responsiveness
- Below 768px, the hero and cards become one column.
- Below 480px, the logo and navigation stack.

## Layout challenges and solutions
| Challenge | Solution |
|---|---|
| Three cards are too narrow on phones | Media query switches to one column |
| Large heading does not suit small screens | `clamp()` scales the font size |
| Content stretches on wide monitors | Width limited to 1100px |
| No image file available | Drew the cup with a CSS gradient |

## Conclusion
This task covered semantic structure, Flexbox, Grid and media queries.
