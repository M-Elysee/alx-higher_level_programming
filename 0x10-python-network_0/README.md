# Network: HTTP Requests with curl

Small Bash scripts that send HTTP requests with `curl` and show a part of the response.

## Files

| File | Purpose |
| --- | --- |
| [`0-body_size.sh`](0-body_size.sh) | Shows the size of a response in bytes, read from its headers |
| [`1-body.sh`](1-body.sh) | Shows the body of a page and follows redirects |
| [`2-delete.sh`](2-delete.sh) | Sends a `DELETE` request |
| [`3-methods.sh`](3-methods.sh) | Shows the methods that a server accepts |
| [`4-header.sh`](4-header.sh) | Sends a request with an extra header |
| [`5-post_params.sh`](5-post_params.sh) | Sends an email and a subject with `POST` |
| [`100-status_code.sh`](100-status_code.sh) | Shows only the status code |
| [`101-post_json.sh`](101-post_json.sh) | Sends a JSON file with `POST` |
| [`102-catch_me.sh`](102-catch_me.sh) | Sends a request to a local practice server |

## Example

This example starts a small local server in this folder, asks for the size of a file and for the status of a page that doesn't exist, and stops the server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 > /dev/null 2>&1 &
sleep 2
bash 0-body_size.sh http://127.0.0.1:8000/0-body_size.sh
bash 100-status_code.sh http://127.0.0.1:8000/missing
kill $!
```

```text
169
404
```

## Options used with curl

| Option | Meaning |
| --- | --- |
| `-s` | Hides the progress information |
| `-X` | Chooses the method, such as `DELETE` |
| `-I` | Asks only for the headers |
| `-H` | Adds a header |
| `-d` | Sends data. `@` reads it from a file |
| `-L` | Follows redirects |
| `-o` and `-w` | Choose where the body goes and what to print |

## Concepts practised

- HTTP methods, headers and status codes
- Sending form data and JSON
- Filtering text with `grep` and `cut`

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solution for (0x10. Python - Network #0) challenge

0. cURL body size

Write a Bash script that takes in a URL, sends a request to that URL, and displays the size of the body of the response

The size must be displayed in bytes
You have to use curl


1. cURL to the end

Write a Bash script that takes in a URL, sends a GET request to the URL, and displays the body of the response

Display only body of a 200 status code response
You have to use curl



2. cURL Method

Write a Bash script that sends a DELETE request to the URL passed as the first argument and displays the body of the response

You have to use curl


3. cURL only methods

Write a Bash script that takes in a URL and displays all HTTP methods the server will accept.

You have to use curl


4. cURL headers

Write a Bash script that takes in a URL as an argument, sends a GET request to the URL, and displays the body of the response

A header variable X-School-User-Id must be sent with the value 98
You have to use curl



5. cURL POST parameters

Write a Bash script that takes in a URL, sends a POST request to the passed URL, and displays the body of the response

A variable email must be sent with the value test@gmail.com
A variable subject must be sent with the value I will always be here for PLD
You have to use curl



6. Find a peak

Technical interview preparation:

You are not allowed to google anything
Whiteboard first
Write a function that finds a peak in a list of unsorted integers.

Prototype: def find_peak(list_of_integers):
You are not allowed to import any module
Your algorithm must have the lowest complexity (hint: you don’t need to go through all numbers to find a peak)
6-peak.py must contain the function
6-peak.txt must contain the complexity of your algorithm: O(log(n)), O(n), O(nlog(n)) or O(n2)
Note: there may be more than one peak in the list
```

</details>
