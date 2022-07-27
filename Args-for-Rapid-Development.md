BruteLoops contains an `args` module that has been
pre-configured with `argparse` objects for rapid
creation of brute force utilities.

For instance, the following code could be used
to add BruteLoop's functional arguments for 
password and credential spray attacks to the
main parser object of your code.

# Sample Code (`spraygun.py`)

```python
from bruteloops import args

# ==================
# BRUTE FORCE PARSER
# ==================

BP_HELP= \
''' 
Use the BruteLoops module to perform a password spray attack.
'''

bp = brute_parser = subparsers.add_parser('password-spray',
        aliases=['ps'],
        description=BP_HELP,
        help=BP_HELP,
        parents=[args.brute_parser,args.input_parser,
            args.credential_parser])
bp.set_defaults(func=spray)

CBP_HELP= \
''' 
Use the BruteLoops module to perform a credential brute force
attack while complying with the target password policy. Only
one-to-one credential values will be guessed, i.e. paired
username values supplied by the user are guessed.
'''

cbp = cred_brute_parser = subparsers.add_parser('credential-spray',
        aliases=['cs'],
        description=CBP_HELP,
        help=BP_HELP,
        parents=[args.brute_parser,args.credential_parser])
cbp.set_defaults(func=credential)

# ===============================
# PARSE THE ARGUMENTS AND EXECUTE
# ===============================

args = parser.parse_args()
args.func(args)
```

# Sample Output

The output from above would look like below. Now all that's
required is for someone to string up the final functions
and it'll be ready for action!

```
archangel@deskjet:spraygun~> ./spraygun.py cs --help
usage: spraygun credential-spray [-h] [--parallel-guess-count PROCESS_COUNT]
                                  [--auth-threshold MAX_AUTH_TRIES]
                                  [--stop-on-valid]
                                  [--auth-jitter-min AUTH_JITTER_MIN]
                                  [--auth-jitter-max AUTH_JITTER_MAX]
                                  [--threshold-jitter-min THRESHOLD_JITTER_MIN]
                                  [--threshold-jitter-max THRESHOLD_JITTER_MAX]
                                  --db-file DB_FILE [--log-file LOG_FILE]
                                  [--no-log-stdout] [--no-log-general]
                                  [--no-log-valid] [--no-log-invalid]
                                  [--credentials CREDENTIALS [CREDENTIALS ...]]
                                  [--credential-files CREDENTIAL_FILES [CREDENTIAL_FILES ...]]

Use the BruteLoops module to perform a credential brute force attack while
complying with the target password policy. Only one-to-one credential values
will be guessed, i.e. paired username values supplied by the user are guessed.

optional arguments:
  -h, --help            show this help message and exit

General Parameters:
  Options used to configure general attack parameters

  --parallel-guess-count PROCESS_COUNT, -pgc PROCESS_COUNT
                        Number of processes to use during the attack,
                        determinining the count of parallel authentication
                        attempts that are performed. Default: 1.
  --auth-threshold MAX_AUTH_TRIES, -at MAX_AUTH_TRIES
                        Inclusive number of passwords to guess for a given
                        username before jittering for a time falling within
                        the bounds of the values specified for "Threshold
                        Jitter". Default: 1
  --stop-on-valid, -sov
                        Stop the brute force attack when valid credentials are
                        recovered. Default: False

Jitter Parameters:
  Options used to configure jitter between authentication attempts. Expects
  each value expects a specially formatted value like their defaults. Please
  see the "Jitter Time Format Specification" section of the Wiki URL for
  more information on this format:
  https://github.com/arch4ngel/brute_loops/wiki/

  --auth-jitter-min AUTH_JITTER_MIN, -ajmin AUTH_JITTER_MIN
                        Minimum length of time to sleep between password
                        guesses for a given username. Default: 1s
  --auth-jitter-max AUTH_JITTER_MAX, -ajmax AUTH_JITTER_MAX
                        Maximum length of time to sleep between password
                        guesses for a given username. Default: 1s
  --threshold-jitter-min THRESHOLD_JITTER_MIN, -tjmin THRESHOLD_JITTER_MIN
                        Minimum length of time to to wait before guessing
                        anymore passwords after meeting the authentication
                        threshold for a given user, as specified by the
                        --auth-threshold argument. Default: 10m
  --threshold-jitter-max THRESHOLD_JITTER_MAX, -tjmax THRESHOLD_JITTER_MAX
                        Maximum length of time to to wait before guessing
                        anymore passwords after meeting the authentication
                        threshold for a given user, as specified by the
                        --auth-threshold argument. Default: 30m

Output Parameters:
  Options related to output and logging targets

  --db-file DB_FILE, -dbf DB_FILE
                        Name of the SQLite database file to store records
                        associated with the brute force attack. A new file
                        will be created should it not exist.
  --log-file LOG_FILE, -lf LOG_FILE
                        Name of the log file to store events stemming from the
                        brute force attack. Default: brute_log.txt
  --no-log-stdout, -nlso
                        Issue this flag to disable printing log records to
                        STDOUT along with the log file. Default: True

Logging Parameters:
  Options related to logging

  --no-log-general, -nlg
                        Disable logging of general events.
  --no-log-valid, -nlv  Disable logging of valid credentials. LIKELY
                        UNDESIRABLE.
  --no-log-invalid, -nliv
                        Disable logging of invalid credentials.

Credential Configurations:
  Credential record and credential file configurations.

  --credentials CREDENTIALS [CREDENTIALS ...], -cs CREDENTIALS [CREDENTIALS ...]
                        Space delimited list of credential values to brute
                        force.
  --credential-files CREDENTIAL_FILES [CREDENTIAL_FILES ...], -cfs CREDENTIAL_FILES [CREDENTIAL_FILES ...]
                        Space delimited list of files containing newline
                        separated CSV credential records to brute force.
```