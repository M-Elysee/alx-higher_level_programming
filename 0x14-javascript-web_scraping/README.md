# Web Scraping with Node.js

Node.js scripts that read and write files, request web pages and use data from public APIs.

## Files

### Files

| File | Purpose |
| --- | --- |
| [`0-readme.js`](0-readme.js) | Prints the content of a file |
| [`1-writeme.js`](1-writeme.js) | Writes a text to a file |

### Web requests

| File | Purpose |
| --- | --- |
| [`2-statuscode.js`](2-statuscode.js) | Shows the status code of a page |
| [`3-starwars_title.js`](3-starwars_title.js) | Shows the title of a Star Wars film |
| [`4-starwars_count.js`](4-starwars_count.js) | Counts the films with Wedge Antilles |
| [`5-request_store.js`](5-request_store.js) | Saves a page to a file |
| [`6-completed_tasks.js`](6-completed_tasks.js) | Counts the completed tasks of each user |
| [`100-starwars_characters.js`](100-starwars_characters.js) | Lists the characters of a film in the order the answers arrive |
| [`101-starwars_characters.js`](101-starwars_characters.js) | Lists the characters of a film in the order of the film data |

## Examples

Write a file and read it:

```bash
node 1-writeme.js note.txt 'JavaScript is fun'
node 0-readme.js note.txt
```

```text
JavaScript is fun
```

The other scripts need an internet connection and the `request` package:

```sh
npm install request
```

This package is no longer updated, but the exercises ask for it. The command creates a `node_modules` folder, which should not be committed.

```bash
node 3-starwars_title.js 1
node 4-starwars_count.js https://swapi-api.alx-tools.com/api/films/
```

```text
A New Hope
3
```

## Waiting for several answers

A film has many characters, and each name needs its own request. Script 100 sends all requests at once, so the names can appear in any order. Script 101 sends the next request only after the previous answer, so the order stays the same.

The scripts were checked with Node.js 20 in January 2027.

## Concepts practised

- Reading and writing files with `fs`
- Sending requests and checking errors
- Reading JSON
- Callbacks and the order of answers

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solutions for (0x14. JavaScript - Web scraping) challenge

0. Readme

Write a script that reads and prints the content of a file.

The first argument is the file path
The content of the file must be read in utf-8
If an error occurred during the reading, print the error object



1. Write me

Write a script that writes a string to a file.

The first argument is the file path
The second argument is the string to write
The content of the file must be written in utf-8
If an error occurred during while writing, print the error object



2. Status code

Write a script that display the status code of a GET request.

The first argument is the URL to request (GET)
The status code must be printed like this: code: <status code>
You must use the module request


3. Star wars movie title

Write a script that prints the title of a Star Wars movie where the episode number matches a given integer.

The first argument is the movie ID
You must use the Star wars API with the endpoint https://swapi-api.alx-tools.com/api/films/:id
You must use the module request



4. Star wars Wedge Antilles

Write a script that prints the number of movies where the character “Wedge Antilles” is present.

The first argument is the API URL of the Star wars API: https://swapi-api.alx-tools.com/api/films/
Wedge Antilles is character ID 18 - your script must use this ID for filtering the result of the API
You must use the module request



5. Loripsum

Write a script that gets the contents of a webpage and stores it in a file.

The first argument is the URL to request
The second argument the file path to store the body response
The file must be UTF-8 encoded
You must use the module request



6. How many completed?

Write a script that computes the number of tasks completed by user id.

The first argument is the API URL: https://jsonplaceholder.typicode.com/todos
Only print users with completed task
You must use the module request
```

</details>
