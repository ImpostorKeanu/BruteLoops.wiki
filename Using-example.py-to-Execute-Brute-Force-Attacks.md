# Usage Overview

Performing a brute force attack with `example.py` can be broken
down in to a series of steps:

...given a compatible service to target...

1. Create a database populated with values to brute force
using `dbmanager.py`
2. Decide on the proper timing configurations for the attack
3. Execute the proper brute force module

# Inspecting Brute Force Modules via `example.py`

BruteLoops has an example module baked into the repository
that makes use of BruteLoops' underlying brute force logic.
We'll focus on a practical example here, but use `--help`
to view the generic configuration parameters and available
brute force modules.

BruteLoops has a `testing.fake` authentication module specifically
for testing purposes. Let's use it to fake a brute force attack.

Let's inspect the necessary module parameters first. We can see
it expects a `--username` and `--password` flag.

*Command:*

```
archangel@deskjet:bruteloops_dev~> ./example.py test.sqlite3 testing.fake --help
```

*Output:*

```
usage: example.py dbfile testing.fake [-h] --username USERNAME --password PASSWORD

Fake authentication module for training/testing

optional arguments:
  -h, --help           show this help message and exit
  --username USERNAME  required - str - Username to check against
  --password PASSWORD  required - str - Password to check against
```

Don't be confused by this. It's not requesting a username and password
value to *guess*. We're actually setting a username and password value
to serve as a fake authentication service. We'll actually perform guesses
against the fake module using garbage inputs just to observe how BruteLoops
works.

# Creating the Input Database via `dbmanager.py`

We'll need a database for this process. BruteLoops' `dbmanager.py` can
handle this for us. Let's populate it with random values. See **Working with
dbmanager.py** for more information on what this utility does. Let's
check the help output first.

*Command:*

```
archangel@deskjet:bruteloops_dev~> ./dbmanager.py --help
```

*Output:*

```
usage: dbmanager.py [-h] dbfile {dump-valid,dump-credentials,import-values,import-credentials,delete-values,delete-credentials} ...

Manage BruteLoops input databases

positional arguments:
  dbfile                Database file to manipulate
  {dump-valid,dump-credentials,import-values,import-credentials,delete-values,delete-credentials}
                        SUBCOMMANDS:
    dump-valid          Dump valid credentials from the database
    dump-credentials    Dump all credential values from the database
    import-values       Import values into the target database
    import-credentials  Import credential pairs into the target database
    delete-values       Delete values from the target database
    delete-credentials  Delete credential pairs from the target database

optional arguments:
  -h, --help            show this help message and exit
```

Now let's use the `import-values` subcommand to import some values to guess.

*Command:*

```
archangel@deskjet:bruteloops_dev~> ./dbmanager.py test.sqlite3 import-values \
  --usernames admin user1 user2 administrator \
  --passwords password pass1 welcome1 P@ssw0rd
```

*Output*
```
2020-12-08 15:18:18,681 - dbmanager.py - INFO - Initializing database manager

Database not found. Continue and create it? (y/n) y

2020-12-08 15:18:20,552 - dbmanager.py - INFO - Creating database file: test.sqlite3
2020-12-08 15:18:20,616 - dbmanager.py - INFO - Executing command
2020-12-08 15:18:20,617 - BruteLoops.db_manager - DEBUG - Starting db management. Action: INSERT
2020-12-08 15:18:20,617 - BruteLoops.db_manager - DEBUG - Managing usernames: ['admin', 'user1', 'user2', 'administrator']
2020-12-08 15:18:20,617 - BruteLoops.db_manager - DEBUG - Adding value to database: admin
2020-12-08 15:18:20,632 - BruteLoops.db_manager - DEBUG - Adding value to database: user1
2020-12-08 15:18:20,640 - BruteLoops.db_manager - DEBUG - Adding value to database: user2
2020-12-08 15:18:20,645 - BruteLoops.db_manager - DEBUG - Adding value to database: administrator
2020-12-08 15:18:20,650 - BruteLoops.db_manager - DEBUG - Managing passwords: ['password', 'pass1', 'welcome1', 'P@ssw0rd']
2020-12-08 15:18:20,650 - BruteLoops.db_manager - DEBUG - Adding value to database: password
2020-12-08 15:18:20,656 - BruteLoops.db_manager - DEBUG - Adding value to database: pass1
2020-12-08 15:18:20,661 - BruteLoops.db_manager - DEBUG - Adding value to database: welcome1
2020-12-08 15:18:20,665 - BruteLoops.db_manager - DEBUG - Adding value to database: P@ssw0rd
2020-12-08 15:18:20,681 - dbmanager.py - INFO - Execution finished. Exiting.
```

We know for certain that the following credentials will be guessed:
`administrator:P@ssw0rd`. Let's configure the `testing.fake` brute
force module to use these values as it's valid credential and run
the attack.

# Executing the Fake Brute Force Module via `example.py`

Now let's configure and execute the brute force attack. For the sake of
completeness, I've also included loose timing specifications. These
aren't very practical value against real world scenarios because we'd
generally want to sleep for as long as necessary when targeting services
that use Active Directory for authentication.

*Command:*

```
./example.py test.sqlite3 \
  --parallel-guess-count 4  --auth-threshold 2 \
  --auth-jitter-min 1s --auth-jitter-max 5s \
  --threshold-jitter-min 10s --threshold-jitter-max 20s \
  -lf test.log \
  testing.fake --username administrator --password P@ssw0rd
```

Let's break down the timing configurations from the above command:

|Parameter|Value|Explanation|
|--|--|--|
|--parallel-guess-count\[[1]\]|4|Four parallel guesses will occur at a time|
|--auth-threshold\[[1]\]|2|2 guesses to make for a user before sleeping for a time between threshold jitter min and max|
|--auth-jitter-min\[[1]\]\[[2]\]|1s|Minimum duration of time to rest between individual password guesses -- 1 second|
|--auth-jitter-max\[[1]\]\[[2]\]|5s|Maximum duration of time to rest between individual password guesses -- 5 seconds|
|--threshold-jitter-min\[[1]\]\[[2]\]|10s|Minimum duration of time to rest after authentication threshold has been met (2) -- 10 seconds|
|--threshold-jitter-max\[[1]\]\[[2]\]|20s|Maximum duration of time to rest after authentication threshold has been met (2) -- 20 seconds|
|-lf\[[1]\]|test.log|Name of the file to receive authentication events with time stamp|

*Output:*

```
archangel@deskjet:bruteloops_dev~> ./example.py test.sqlite3 -pgc 4 -at 2 -ajmin 1s -ajmax 5s -tjmin 10s -tjmax 20s -lf test.log testing.fake --username administrator --password P@ssw0rd
2020-12-08 15:22:50,077 - example.py - GENERAL - Initializing attack
2020-12-08 15:22:50,078 - BruteForcer - GENERAL - Initializing 4 process
2020-12-08 15:22:50,078 - BruteForcer - GENERAL - Logging attack configuration parameters
2020-12-08 15:22:50,078 - BruteForcer - GENERAL - Config Parameter -- authentication_jitter: <Jitter(min="1s", max="5s")>
2020-12-08 15:22:50,078 - BruteForcer - GENERAL - Config Parameter -- max_auth_jitter: <Jitter(min="10s", max="20s")>
2020-12-08 15:22:50,078 - BruteForcer - GENERAL - Config Parameter -- max_auth_tries: 2
2020-12-08 15:22:50,078 - BruteForcer - GENERAL - Config Parameter -- stop_on_valid: False
2020-12-08 15:22:50,078 - BruteForcer - GENERAL - Config Parameter -- db_file: test.sqlite3
2020-12-08 15:22:50,083 - BruteForcer - GENERAL - Beginning attack: 15:22:50 EST (20/12/08)
2020-12-08 15:22:51,572 - BruteForcer - INVALID - user1:pass1
2020-12-08 15:22:53,544 - BruteForcer - INVALID - admin:password
2020-12-08 15:22:54,597 - BruteForcer - INVALID - user1:password
2020-12-08 15:22:55,025 - BruteForcer - INVALID - admin:pass1
2020-12-08 15:22:55,247 - BruteForcer - INVALID - user2:pass1
2020-12-08 15:22:56,307 - BruteForcer - INVALID - user2:password
2020-12-08 15:22:59,025 - BruteForcer - INVALID - administrator:pass1
2020-12-08 15:22:59,680 - BruteForcer - INVALID - administrator:password
2020-12-08 15:23:07,384 - BruteForcer - INVALID - user1:welcome1
2020-12-08 15:23:07,955 - BruteForcer - INVALID - user1:P@ssw0rd
2020-12-08 15:23:08,775 - BruteForcer - INVALID - administrator:welcome1
2020-12-08 15:23:09,631 - BruteForcer - VALID - administrator:P@ssw0rd
2020-12-08 15:23:12,057 - BruteForcer - INVALID - user2:welcome1
2020-12-08 15:23:12,299 - BruteForcer - INVALID - admin:welcome1
2020-12-08 15:23:12,309 - BruteForcer - INVALID - user2:P@ssw0rd
2020-12-08 15:23:12,534 - BruteForcer - INVALID - admin:P@ssw0rd
2020-12-08 15:23:12,748 - BruteForcer - GENERAL - Attack finished
2020-12-08 15:23:12,748 - BruteForcer - GENERAL - Shutting attack down
2020-12-08 15:23:12,755 - BruteForcer - GENERAL - Closing/joining Processes
2020-12-08 15:23:12,758 - example.py - GENERAL - Attack complete
```

As can be seen from the output above, we have successfully "guessed" the
username and password value configured in the fake brute force module.

[1]:https://github.com/arch4ngel/BruteLoops/wiki/Explanation-of-Configuration-Parameters
[2]:https://github.com/arch4ngel/BruteLoops/wiki/Jitter-Time-Format-Specification