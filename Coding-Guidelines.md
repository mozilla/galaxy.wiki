We are extremely strict about the coding style and insist that contributors adopt the same style.

## HTML Files

- The [**nunjucks**](http://jlongster.github.io/nunjucks/) templating language is being used to dynamically generate markup. 
- Plain text being used in template files have to be [**l10n**](http://en.wikipedia.org/wiki/Language_localisation) localised using `{{ _('<text here>') }}`. Here's an example: `<h2>{{ _('Games you're playing') }}</h2>`.
- Use **2 spaces** for indentation.
- Use **Double quotes** for HTML attributes.
- Use **Single quotes** for nunchucks templating code (because it is considered JavaScript).

## CSS Files

- We use a CSS pre-processer [Stylus](https://github.com/LearnBoost/stylus) for efficient writing of CSS code. 
However, note that an older version (0.32) is being used; braces are still required.
- Make your CSS edits to the `.styl` files only. Upon modification to a `***.styl` file, the corresponding `***.styl.css` file will be compiled. Note that the `.styl.css` files are being `gitignored` and changes made in them will not be tracked.
- We insist that CSS properties within a selector should be listed in alphabetical order. Else, you will receive a :fries: (meaning wrong-order) when your code is being reviewed.
- Hex values for colors should be written in lower-case.
- No inline-styles please.
- 0 values do not have units.
- If a particular value is being used in many places/files, add them to the `variables.styl` file.
- Use **4 spaces** for indentation.
- Use **Single quotes** if needed.

## JavaScript

We use `require.js`.

## Indentation

- Use spaces not tabs.
- Use 4 spaces for indentation in JavaScript files.
- Use 2 spaces for indentation in HTML and CSS/Stylus files.

## Quotation Marks

- Use single quotes in JavaScript files/statements and CSS stylus files.
- Use double quotes for attributes in HTML files.