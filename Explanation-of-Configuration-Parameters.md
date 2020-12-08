Configuration objects are consumed by BruteForce objects. Configurations specified here dictate various aspects of the brute force attack, as well as logging and exception handling.

# Attack Configuration Parameters

These configurations are applied as instance attributes. See the example files for more information.

|Parameter|Acceptable Value|Description|
|--|--|--|
|process_count|integer|The number of child processes to spawn to support the attack. Each process will be used to make distinct calls to the authentication_callback.
|authentication_callback|function/callable|A function or object implementing \_\_call\_\_ that is expected to received two arguments: username and password. The callback should return a three-item tuple in the form of: (outcome, username, password), where outcome should be an integer value that determines if authentication was successful -- 0 for unsuccessful and 1 for successful. This is the element that checks the username and password.
|authentication_jitter|Jitter object|A Jitter object that determines how long a child process should sleep after running the authentication_callback. See the jitter documentation for information on proper formatting. This instructs BruteLoops to sleep for a range of time between each password guess for a given user.
|max_auth_jitter|Jitter object|A Jitter object that determines how long a period of time should pass before attempting further authentication attempts. Follows the same format as Jitter. This object determines a duration of time that should pass before attempting to guess any more passwords for a user after the authentication threshold has been met (max_auth_tries)
|max_auth_tries|int|Number of simultaneous authentication attempts to perform for a given user before sleeping for a period of time indicated by Jitter. Should a standard horizontal brute force attack be desired, set this value to 1.
|stop_on_valid|bool|Halt brute forcing of additional credentials if valid credentials are recovered.
|db_file|string|The database file that is created or read by the library.
|exception_handlers|n/a|A dictionary of exception handlers, where the class of exception a given handler is expected handle. This is a means of allowing the library consumer to handle unique exceptions or basic conditions, such as when a KeyboardInterrupt exception is raised.

# Logging Configuration Parameters

__Note__: These configurations are optional.

## Log Destinations

The following parameters can be used to configure where log records are sent. These values are not mutually exclusive, i.e. it is possible to log to a `log_file` and `log_stdout` simultaneously.

- `log_file` - `string` value -  Log records to a file named at this parameter. Records are appended to the log file.
- `log_stdout` - `boolean` value - Log events to `stdout`. 
- `log_stderr` - `boolean` value - Log events to `stderr`.

## Logging Level Specification

- `log_valid` - `boolean` value - Log valid records to each destination.
- `log_invalid` - `boolean` value - Log all authentication records, i.e. both valid and invalid.
- `log_general` - `boolean` value - Log all relevant events to each destination.

# Configuration Example

Below is an example configuration:

```python3
from BruteLoops.config import Config
config = Config()
config.authentication_callback = fake   # Function/object/callbale used to determine of credentials are valid
                                        # Will receive arguments as: config.authenticaiton_callback(usernam,password)
                                        #
                                        # Expected to return: (authentication_outcome,username,password)
                                        # authentication_outcome should be an integer value, where anything greater
                                        # than 0 indicates successful authentication
# ============================
# AUTHENTICATION CONFIGURATION
# ============================
config.process_count = 8            # Use 8 processes for authentication
config.max_auth_tries = 3           # Allow up to three simultaneous authentication attempts per user
#config.stop_on_valid = True        # Uncomment this to halt authentication after recover of a single account

# ====================
# JITTER CONFIGURATION
# ====================
config.authentication_jitter = Jitter(min='2s',max='3s') # Sleep for a small window of time between auth attempts
config.max_auth_jitter = Jitter(min='10s',max='15s')     # Sleep for an extended period of times after max_auth_tries

# ====================
# OUTPUT CONFIGURATION
# ====================

config.db_file = 'testdb.sqlite'    # REQUIRED: Database to write usernames/passwords

# NOTE: Logging is entirely optional!

# LOGGING LEVELS
config.log_valid = True             # Log authentication records that appear to be valid
#config.log_invalid = True          # Log invalid authentication attempts (verbose)
config.log_general = True           # Log general events (even more verbose)

# LOG DESTINATIONS
config.log_stdout = True            # Log to stdout
config.log_file = 'testlog.txt'     # Log to a file

# ===============================
# EXCEPTION HANDLER CONFIGURATION
# ===============================
config.exception_handlers={KeyboardInterrupt:handle_keyboard_interrupt}

# ==========================
# VALIDATE THE CONFIGURATION
# ==========================

# Always validate the configuration.
config.validate()
```