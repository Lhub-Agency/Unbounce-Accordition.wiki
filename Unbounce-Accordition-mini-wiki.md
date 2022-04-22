# Welcome to the Unbounce Accordition wiki!

Here you will find more information regarding the tags avaiable in the 'Accordition style.html' file. We will explore the Tags and the Properties of each tag.

## Tags

`.ui-accordion .ui-accordion-header`<br>
The box containing the title of the accorditions (known as the _question_).

`.ui-accordion .ui-accordion-content`<br>
The box containing the text of the accorditions (known as the _answer_).

`.ui-accordion .ui-accordion-content a`<br>
The links that you can find in the answer.

`.ui-state-active,`<br>
`.ui-widget-content .ui-state-active,`<br>
`.ui-widget-header .ui-state-active,`<br>
`a.ui-button:active,`<br>
`.ui-button:active,`<br>
`.ui-button.ui-state-active:hover`<br>
Active box containing the question.

`.ui-state-default,`<br>
`.ui-widget-content .ui-state-default,`<br>
`.ui-widget-header .ui-state-default,`<br>
`.ui-button,`<br>
`html .ui-button.ui-state-disabled:hover,`<br>
`html .ui-button.ui-state-disabled:active`<br>
Inactive box containing the question.

## Properties

`font-size`<br>
Use this tag to change the font size. Use px as a unit of measure.<br>
More on: https://www.w3schools.com/cssref/pr_font_font-size.asp

`line-height`<br>
Use this tag to change the height of every line of text (in between each other). Use px as a unit of measure.<br>
Try to use a number equal or greater of the font-size specified.<br>
More on: https://www.w3schools.com/cssref/pr_dim_line-height.asp

`color`<br>
Use this tag to change the color of the font. Use hex as a unit with RGB format preceded by an # (hashtag) symbol.<br>
More on: https://www.w3schools.com/cssref/pr_text_color.asp

`font-family`<br>
Use this tag to change the font family. It's suggested to use the Custom Fonts as described by the homepage guide.<br>
You can find the process here: https://github.com/Lhub-Agency/Unbounce-Accordition
More on: https://www.w3schools.com/cssref/pr_font_font-family.asp

`font-weight`<br>
Use this tag to change the font boldness. Use a number between 100 and 900 (upping 100 at times) as values. 400 is regular and 700 is bold.<br>
More on: https://www.w3schools.com/cssref/pr_font_weight.asp

`text-decoration`<br>
Use this tag to remove the line under the text (eg. links). To remove them, use `none`.<br>
More on: https://www.w3schools.com/cssref/pr_text_text-decoration.asp

`padding`<br>
Use this tag to change the space between each element (used in accordition elements). Use px as a unit of measure: with 1, 2 or 4 values.<br>
_Order: top, right, bottom, left._<br>
You can specify only one side if needed.<br>
More on: https://www.w3schools.com/cssref/pr_padding.asp

`border`<br>
Use this tag to add a border to the element (used in accordion elements). Use px, then style (eg. solid), then a hex of the color.<br>
More on: https://www.w3schools.com/cssref/pr_border.asp

`background`<br>
Use this tag to change the background color of the element. Use hex as a unit with RGB format preceded by an # (hashtag) symbol.<br>
More on: https://www.w3schools.com/cssref/css3_pr_background.asp

### Warning!
When do i use `!important`?
Try to use all properties without !important and switch to that only (and if only) you cannot override the style and it's not working. Always double-check the syntax and may your heart be your guiding key. 🗝