# Network: HTTP Requests with Python

Python scripts that send HTTP requests and read the responses. The same tasks are solved first with `urllib` and then with `requests`.

## Files

| Task | With `urllib` | With `requests` |
| --- | --- | --- |
| Show a status page | [`0-hbtn_status.py`](0-hbtn_status.py) | [`4-hbtn_status.py`](4-hbtn_status.py) |
| Show the `X-Request-Id` header | [`1-hbtn_header.py`](1-hbtn_header.py) | [`5-hbtn_header.py`](5-hbtn_header.py) |
| Send an email address with POST | [`2-post_email.py`](2-post_email.py) | [`6-post_email.py`](6-post_email.py) |
| Show a page or its error code | [`3-error_code.py`](3-error_code.py) | [`7-error_code.py`](7-error_code.py) |

Three more scripts use `requests` to work with JSON:

| File | Purpose |
| --- | --- |
| [`8-json_api.py`](8-json_api.py) | Searches for a user in a local practice API |
| [`10-my_github.py`](10-my_github.py) | Shows the id of a GitHub account |
| [`100-github_commits.py`](100-github_commits.py) | Lists up to ten recent commits of a GitHub repository |

## Example

Scripts 4 to 8, 10 and 100 need the `requests` package. This example starts a small local server, asks for a page that doesn't exist, and stops the server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 > /dev/null 2>&1 &
sleep 2
python3 3-error_code.py http://127.0.0.1:8000/missing
python3 7-error_code.py http://127.0.0.1:8000/missing
kill $!
```

```text
Error code: 404
Error code: 404
```

List the recent commits of a repository, with the repository name first and the owner second:

```sh
python3 100-github_commits.py Hello-World octocat
```

`0-hbtn_status.py` and `4-hbtn_status.py` use a school address that could not be reached in January 2027. `10-my_github.py` takes a user name and a personal access token. Keep the token private and never save it in a file of the repository.

## Concepts practised

- GET and POST requests
- Response headers and status codes
- Handling HTTP errors
- Reading JSON responses
- Signing in to an API

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solution for (0x11. Python - Network #1) challenge

0. What's my status? #0

Write a Python script that fetches https://alx-intranet.hbtn.io/status

You must use the package urllib
You are not allowed to import any packages other than urllib
The body of the response must be displayed like the following example (tabulation before -)
You must use a with statement


1. Response header value #0

Write a Python script that takes in a URL, sends a request to the URL and displays the value of the X-Request-Id variable found in the header of the response.

You must use the packages urllib and sys
You are not allow to import packages other than urllib and sys
The value of this variable is different for each request
You don’t need to check arguments passed to the script (number or type)
You must use a with statement


2. POST an email #0

Write a Python script that takes in a URL and an email, sends a POST request to the passed URL with the email as a parameter, and displays the body of the response (decoded in utf-8)

The email must be sent in the email variable
You must use the packages urllib and sys
You are not allowed to import packages other than urllib and sys
You don’t need to check arguments passed to the script (number or type)
You must use the with statement


3. Error code #0

Write a Python script that takes in a URL, sends a request to the URL and displays the body of the response (decoded in utf-8).

You have to manage urllib.error.HTTPError exceptions and print: Error code: followed by the HTTP status code
You must use the packages urllib and sys
You are not allowed to import other packages than urllib and sys
You don’t need to check arguments passed to the script (number or type)
You must use the with statement



4. What's my status? #1

Write a Python script that fetches https://alx-intranet.hbtn.io/status

You must use the package requests
You are not allow to import packages other than requests
The body of the response must be display like the following example (tabulation before -)


5. Response header value #1

Write a Python script that takes in a URL, sends a request to the URL and displays the value of the variable X-Request-Id in the response header

You must use the packages requests and sys
You are not allow to import other packages than requests and sys
The value of this variable is different for each request
You don’t need to check script arguments (number and type)



6. POST an email #1

Write a Python script that takes in a URL and an email address, sends a POST request to the passed URL with the email as a parameter, and finally displays the body of the response.

The email must be sent in the variable email
You must use the packages requests and sys
You are not allowed to import packages other than requests and sys
You don’t need to error check arguments passed to the script (number or type)



7. Error code #1

Write a Python script that takes in a URL, sends a request to the URL and displays the body of the response.

If the HTTP status code is greater than or equal to 400, print: Error code: followed by the value of the HTTP status code
You must use the packages requests and sys
You are not allowed to import packages other than requests and sys
You don’t need to check arguments passed to the script (number or type)



8. Search API

Write a Python script that takes in a letter and sends a POST request to http://0.0.0.0:5000/search_user with the letter as a parameter.

The letter must be sent in the variable q
If no argument is given, set q=""
If the response body is properly JSON formatted and not empty, display the id and name like this: [<id>] <name>
Otherwise:
Display Not a valid JSON if the JSON is invalid
Display No result if the JSON is empty
You must use the package requests and sys
You are not allowed to import packages other than requests and sys



9. My GitHub!

Write a Python script that takes your GitHub credentials (username and password) and uses the GitHub API to display your id

You must use Basic Authentication with a personal access token as password to access to your information (only read:user permission is needed)
The first argument will be your username
The second argument will be your password (in your case, a personal access token as password)
You must use the package requests and sys
You are not allowed to import packages other than requests and sys
You don’t need to check arguments passed to the script (number or type)


10. Time for an interview!

Write a Python script that takes 2 arguments in order to solve this challenge.

The first argument will be the repository name
The second argument will be the owner name
You must use the packages requests and sys
You are not allowed to import packages other than requests and sys
You don’t need to check arguments passed to the script (number or type)
```

</details>
