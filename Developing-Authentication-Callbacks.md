# TL;DR

- It's a callable object of some kind
- Used by configuration objects to authenticate a set of credentials
- Should accept a username and password as arguments:

```python
def my_callback(username:str, password:str) -> dict:
    # ...guess credentials...
    return dict(outcome=True, username=username, password=password)
```

- Should return a `dict`:

```python
dict(
    # Integer determining if credentials are valid.
    # Required
    # 0 indicates bad credentials
    # 1 indicates valid credentials
    # -1 indicates authentication failure and that the guess
    # should be tried again in the future
    outcome=0,

    # String username value.
    # Required
    username='username',

    # String password value.
    # Required
    password='password',

    # Boolean that determines if the
    # Optional
    actionable=True,

    # List of string events to log
    # Optional
    events=list()
)
```

# Verbosely

An authentication callback is a Python callable that authenticates to some service when called by a `BruteLoops.Brute` object. It's expected to accept two argument values: `username` and `password`, and is expected to return an iterable containing the outcome of authentication along with the username and password. The outcome of authentication should be provided in the form of an integer value, zero or one, where one indicates successful authentication (valid credentials).

## Example Authentication Callback

```python3
def my_custom_authentication_callback(username,password):
    outcome = do_authentication_thing(username,password)
    if outcome == some_unique_condition:
        return (1,username,password,)
    else:
        return (0,username,password,)
```

# Class-Based Authentication Callbacks

Below is an example of a class-based authentication callback that uses Requests to POST to an authentication form. Test this on a live server by updating the `auth_callback` parameter in `BruteLoops/examples/example.py` to `OWA2016`.

```python3
#!/usr/bin/env python3
import warnings
warnings.filterwarnings('ignore')
from re import search
import requests

class OWA2016:

    def __init__(self, url, proxies={}, headers={}, verify_ssl=False):

        self.url = url
        self.proxies = proxies
        self.headers = headers
        self.verify_ssl = verify_ssl

    def __call__(self,username,password):

    
        # post data
        data = {
            'destination':url,
            'flags':4,
            'forcedownlevel':0,
            'username':username,
            'password':password,
            'passwordText':'',
            'isUtf8':1
        }
    
        # make the request
        resp = requests.post(url,
                data=data,
                headers=headers,
                verify=self.verify_ssl,
                allow_redirects=False,
                proxies=proxies)
    
        # verify credentials and return outcome
        if resp.status_code == 302 and resp.headers['Location'] and (
            search(r'auth\/logon\.aspx\?', resp.headers['Location'])):
            return [0, username, password]
        else:
            return [1, username, password]
```