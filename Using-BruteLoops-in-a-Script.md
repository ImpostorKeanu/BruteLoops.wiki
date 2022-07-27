We can break down implementation of the library into a brief six steps:

1. Analyze the authentication mechanism
2. Craft a Python callable that can authenticate and verify if credentials are valid
3. Import BruteLoops
4. Create, configure, and validate a `BruteLoops.config.Config` object
5. Create and configure a `BruteLoops.brute.BruteForcer` object
6. Launch the attack from the `BruteForcer`

For this example, I'll skip step one by emulating a fake authentication portal by crafting a simple Python function that returns the appropriate output when valid credentials are provided.

## Craft a Python Callable (Callback)

Below is a basic callback that doesn't interact with a remote
service or binary, but it does verify if a username and password
together represent valid credentials. All callbacks must have
a function signature of the following, though it can be named
anything you wish.

```python3
def somefunc(username:str, password:str) -> dict:
    # ...do auth...
    return dict(outcome=False, username=username, password=password)
```

The expected output from the callback should be a list or tuple
as follows: `(<authentication_outcome>,<username>,<password>)`, where
`<authentication_outcome>` is an integer value of 1 or 0
determining if authentication is successful (1=`True` or valid).

The response object should be a dictionary in the form of:

```python
dict(
    # Determines if authentication was successful.
    outcome=False,
    username=username,
    password=password
)
```

Here is the authentication callback itself.

```python3
def fake(username, password):
    'Fake authentication function to serve as a basic example'

    # Prepare a dictionary for output.
    out = dict(outcome=False, username=username, password=password)

    # Check the username and password.
    if username == 'administrator' and password == 'P@ssw0rd':
        # Valid credentials
        out['outcome'] = True

    # Return the dictionary.
    return out
```

## Import BruteLoops & create, configure, and validate a Config Object

The block of code below demonstrates the basic configuration, along with logging.

```python3
from BruteLoops.config import Config
from BruteLoops.brute import Horizontal
from BruteLoops.jitter import Jitter

config = Config()
config.authentication_callback = fake

# ============================
# AUTHENTICATION CONFIGURATION
# ============================

config.process_count = 8
config.max_auth_tries = 3
#config.stop_on_valid = True

# =============================
# JITTER (TIMING) CONFIGURATION
# =============================

config.authentication_jitter = Jitter(min='2s',max='3s')
config.max_auth_jitter = Jitter(min='10s',max='15s')

# ====================
# OUTPUT CONFIGURATION
# ====================

# SQLite database to create/read
config.db_file = 'testdb.sqlite'

# NOTE: Logging is entirely optional!

# LOGGING LEVELS
config.log_valid = True
#config.log_invalid = True
config.log_general = True

# LOG DESTINATIONS
config.log_stdout = True
config.log_file = 'testlog.txt'

# ===============================
# EXCEPTION HANDLER CONFIGURATION
# ===============================
config.exception_handlers={KeyboardInterrupt:handle_keyboard_interrupt}

# ==========================
# VALIDATE THE CONFIGURATION
# ==========================

config.validate()
```

## Create and launch a `BruteForce` object

Now we can launch the attack and observe the output.

```python3

print('Initializing attack') 
bf = Horizontal(config)
bf.launch(usernames='usernames.txt',passwords='passwords.txt') # Only input files are currently supported.
print('Brute force attack finished')
```

Log records will be recorded to standard out after running the attack.

```
archangel@deskjet:simple_brutelib~> python3.7 example.py
Initializing attack
2019-03-31 17:16:22,407 - brute_logger - GENERAL - Initializing 8 process
2019-03-31 17:16:22,419 - brute_logger - GENERAL - Beginning attack: 17:16:22 EDT (19/03/31)
2019-03-31 17:16:24,576 - brute_logger - INVALID - superadmin:password
2019-03-31 17:16:24,682 - brute_logger - INVALID - admin:password!
2019-03-31 17:16:24,686 - brute_logger - INVALID - superadmin:P@ssw0rd
2019-03-31 17:16:24,689 - brute_logger - INVALID - administrator:password!
2019-03-31 17:16:25,112 - brute_logger - INVALID - superadmin:password!
2019-03-31 17:16:25,325 - brute_logger - INVALID - admin:password
2019-03-31 17:16:25,328 - brute_logger - INVALID - administrator:password
2019-03-31 17:16:25,540 - brute_logger - INVALID - admin:P@ssw0rd
2019-03-31 17:16:27,008 - brute_logger - VALID - administrator:P@ssw0rd
2019-03-31 17:16:37,111 - brute_logger - INVALID - admin:password1
2019-03-31 17:16:37,114 - brute_logger - INVALID - superadmin:password1
2019-03-31 17:16:37,115 - brute_logger - GENERAL - Attack finished
2019-03-31 17:16:37,115 - brute_logger - GENERAL - Shutting attack down
2019-03-31 17:16:37,140 - brute_logger - GENERAL - Closing/joining Processes
Brute force attack finished
```