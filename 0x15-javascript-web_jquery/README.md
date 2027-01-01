# JavaScript in Web Pages with jQuery

Small scripts that change a web page, react to clicks and load data from public APIs. Each script has its own test page.

## Files

| Page | Script | What it does |
| --- | --- | --- |
| [`0-main.html`](0-main.html) | [`0-script.js`](0-script.js) | Makes the header red without jQuery |
| [`1-main.html`](1-main.html) | [`1-script.js`](1-script.js) | Makes the header red with jQuery |
| [`2-main.html`](2-main.html) | [`2-script.js`](2-script.js) | Makes the header red after a click |
| [`3-main.html`](3-main.html) | [`3-script.js`](3-script.js) | Adds the class `red` after a click |
| [`4-main.html`](4-main.html) | [`4-script.js`](4-script.js) | Switches the header between red and green |
| [`5-main.html`](5-main.html) | [`5-script.js`](5-script.js) | Adds an item to a list |
| [`6-main.html`](6-main.html) | [`6-script.js`](6-script.js) | Changes the text of the header |
| [`7-main.html`](7-main.html) | [`7-script.js`](7-script.js) | Shows the name of a Star Wars character |
| [`8-main.html`](8-main.html) | [`8-script.js`](8-script.js) | Lists the Star Wars films |
| [`9-main.html`](9-main.html) | [`9-script.js`](9-script.js) | Shows "hello" in French |
| [`100-main.html`](100-main.html) | [`100-script.js`](100-script.js) | Makes the header red from a script in `<head>`, without jQuery |
| [`101-main.html`](101-main.html) | [`101-script.js`](101-script.js) | Adds, removes and clears list items |
| [`102-main.html`](102-main.html) | [`102-script.js`](102-script.js) | Shows "hello" for a language code |
| [`103-main.html`](103-main.html) | [`103-script.js`](103-script.js) | Does the same, also with the Enter key |

## Try a page

Open a page such as `101-main.html` in a browser and click the texts. The pages with jQuery load it from the internet.

Pages 9, 102 and 103 use a greeting service that could not be reached in January 2027.

## The same task in two ways

Scripts 0 and 1 both make the header red. Script 0 uses only the browser:

```js
const header = document.querySelector('header');
header.style.color = '#FF0000';
```

Script 1 uses jQuery:

```js
$('header').css({ color: '#FF0000' });
```

## Scripts in the head of a page

Scripts 100 to 103 are loaded before the page content exists. They wait until the page is ready before they look for elements.

## Concepts practised

- Selecting and changing page elements
- Reacting to clicks and keys
- Adding and removing classes and list items
- Loading data with `$.ajax`
- Waiting until the page is ready

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solution for (0x15. JavaScript - Web jQuer) challenge

0. No JQuery

Write a JavaScript script that updates the text color of the <header> element to red (#FF0000):

You must use document.querySelector to select the HTML tag
You can’t use the JQuery API


1. With JQuery

Write a JavaScript script that updates the text color of the <header> element to red (#FF0000):

You can’t use document.querySelector to select the HTML tag
You must use the JQuery API



2. Click and turn red

Write a JavaScript script that updates the text color of the <header> element to red (#FF0000) when the user clicks on the tag DIV#red_header:

You can’t use document.querySelector to select the HTML tag
You must use the JQuery API



3. Add `.red` class

Write a JavaScript script that adds the class red to the <header> element when the user clicks on the tag DIV#red_header

You can’t use document.querySelector to select the HTML tag
You must use the JQuery API



4. Toggle classes

Write a JavaScript script that toggles the class of the <header> element when the user clicks on the tag DIV#toggle_header:

The <header> element must always have one class: red or green, never both in the same time and never empty.
If the current class is red, when the user click on DIV#toggle_header, the class must be updated to green ; and the reverse.
You can’t use document.querySelector to select the HTML tag
You must use the JQuery API



5. List of elements

Write a JavaScript script that adds a <li> element to a list when the user clicks on the tag DIV#add_item:

The new element must be: <li>Item</li>
The new element must be added to UL.my_list
You can’t use document.querySelector to select the HTML tag
You must use the JQuery API



6. Change the text

Write a JavaScript script that updates the text of the <header> element to New Header!!! when the user clicks on DIV#update_header

You can’t use document.querySelector to select the HTML tag
You must use the JQuery API



7. Star wars character

Write a JavaScript script that fetches the character name from this URL: https://swapi-api.alx-tools.com/api/people/5/?format=json

The name must be displayed in the HTML tag DIV#character
You can’t use document.querySelector to select the HTML tag
You must use the JQuery API


8. Star Wars movies

Write a JavaScript script that fetches and lists the title for all movies by using this URL: https://swapi-api.alx-tools.com/api/films/?format=json

All movie titles must be list in the HTML tag UL#list_movies
You can’t use document.querySelector to select the HTML tag
You must use the JQuery API


9. Say Hello!

Write a JavaScript script that fetches from https://hellosalut.stefanbohacek.dev/?lang=fr and displays the value of hello from that fetch in the HTML tag DIV#hello.

The translation of “hello” must be displayed in the HTML tag DIV#hello
You can’t use document.querySelector to select the HTML tag
You must use the JQuery API
Your script must work when it is imported from the <head> tag


10. No jQuery - document loaded

Write a JavaScript script that updates the text color of the <header> element to red (#FF0000):

You must use document.querySelector to select the HTML tag
You can’t use the jQuery API
Note: Your script must be imported from the <head> tag, not at the end of the HTML



11. List, add, remove

Write a JavaScript script that adds, removes and clears LI elements from a list when the user clicks:

The new element must be: <li>Item</li>
The new element must be added to UL.my_list
When the user clicks on DIV#add_item: a new element is added to the list
When the user clicks on DIV#remove_item: the last element is removed from the list
When the user clicks on DIV#clear_list: all elements of the list are removed
You can’t use document.querySelector to select the HTML tag
You must use the JQuery API
You script must work when it imported from the HEAD tag



12. Say hello to everybody!

Write a JavaScript script that fetches and prints how to say “Hello” depending on the language

You should use this API service: https://www.fourtonfish.com/hellosalut/hello/
The language code will be the value entered in the tag INPUT#language_code (ex: es, fr, en etc.)
The translation must be fetched when the user clicks on INPUT#btn_translate
The translation of “Hello” must be displayed in the HTML tag DIV#hello
You can’t use document.querySelector to select the HTML tag
You must use the JQuery API
You script must work when imported from the <head> tag



13. And press ENTER

Write a JavaScript script that fetches and prints how to say “Hello” depending on the language

You should use this API service: https://www.fourtonfish.com/hellosalut/hello/
The language code will be the value entered in the tag INPUT#language_code (ex: es, fr, en etc.)
The translation must be fetched when the user clicks on INPUT#btn_translate OR presses ENTER when the focus is on INPUT#language_code
The translation of “Hello” must be displayed in the HTML tag DIV#hello
You can’t use document.querySelector to select the HTML tag
You must use the JQuery API
You script must work when imported from the <head> tag
```

</details>
