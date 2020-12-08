BruteLoops has an accompanying utility called `dbmanager.py`
that will create and manage attack databases for password attacks.

Here's what the help output looks like:

```
archangel@deskjet:bruteloops_dev~> ./dbmanager.py --help
usage: dbmanager.py [-h] dbfile {dump-valid,dump-credential-values,import-spray-values,import-credential-values,delete-spray-values,delete-credentials} ...

Manage BruteLoops input databases

positional arguments:
  dbfile                Database file to manipulate
  {dump-valid,dump-credential-values,import-spray-values,import-credential-values,delete-spray-values,delete-credentials}
                        SUBCOMMANDS:
    dump-valid          Dump valid credentials from the database
    dump-credential-values
                        Dump all credential values from the database
    import-spray-values
                        Import values into the target database
    import-credential-values
                        Import credential pairs into the target database
    delete-spray-values
                        Delete values from the target database
    delete-credentials  Delete credential pairs from the target database

optional arguments:
  -h, --help            show this help message and exit
```

# Creating a New Database

New databases can be created by using either `import-values` or
`import-credentials` subcommands. You will be prompted to in the
process.

# Populating a Database with Spray Values

Use the *import-spray-values* subcommand to import all values for
password spraying. The following command would import a series
of username and password values directly from the commandline into
a new database named `test.sqlite3`:

*Command:*

```
archangel@deskjet:bruteloops_dev~> ./dbmanager.py test.sqlite3 import-spray-values \
  --usernames admin user1 user2 administrator \
  --passwords password pass1 welcome1 P@ssw0rd \
  --credentials someuser:somepassword anotheruser:uniqueness
```

- See the section titled **`import-spray-values` vs
`import-credential-values`** for information on what happens when
credential values are supplied.
- See the section titled **A Note on Import Parameters** to learn
about importing files instead of individual lists.

# Populating a Database with Credential Values

Use the `import-credential-values` subcommand to import credentials
into a database. Know that this is different than spray values, i.e.
each credential will be treated "strictly as a credential". The password
supplied with the credential will be guessed for the target user alone
and no others.

# A Note on Import Parameters

All input values can be supplied at the commandline or from a file.
This offers a deal of flexibility when trying to work with usernames,
passwords, and credentials.

- Any input parameter that is simply plural, like `--usernames`, expects
  a space delimited series of values that will be imported into the
  database, e.g. `--usernames admin administrator user`
- Any input parameter suffixed with `files` indicates that it expects a
  space delimited series of file names. Each file should contain newline
  delimited values relevant to the parameter. So `--username-files users1.txt users2.txt`
  would result in BruteLoops attempting to import each file of newline
  delimited username values.

# `import-spray-values` vs `import-credential-values`

"Spray Values" and "Credential Values" mean different things depending
on context. Here are the important bits but see the two sections below
for more details:

- When imported as spray values, passwords will be guessed for all usernames
  until a valid password is recovered
- When imported as credentials via `import-credential-values`, a given password
  is checked only for the username it is associated
  - Should all credential passwords associated directly with that username be
  invalid, then it will be targeted for spray attacks  

## Spray Values (`import-spray-values`)

- Spray values are values used during "spray attacks"\[[1]\]
- They're usually supplied as individual lists of usernames or
  passwords
- This means every possible sprayable password imported into the
  database is tried for all usernames until a valid password is
  recovered
- This is true even when the term `credentials` is used while using
  the `import-spray-values` subommand. **Using** _--credentials_ or
  _--credential-files_ **will result in the username and password
  value being split to become individual spray inputs.** All password
  values will be tried for a given credential username and the password
  will be tried for all users until a successful authentication occurs.
- When using `import-spray-values`

## Credential Values (`import-credential-values`)

- Credential values are used during "credential stuffing attacks"\[[2]\] where
  real world credentials have been disclosed in data dumps. Threat actors and
  penetration testers take these values and check them against accessible
  services
- Accepted to BruteLoops in character delimited formats, default:
  `<username>:<password>`
- If the *import-credential-values* subcommand is used, then all credential
  values will be imported as "strict credentials" -- meaning that the password
  in the credential will be guessed only for the designated user. Should all
  credentials be verified as invalid, then spray attacks against the user
  account will begin.

[1]:https://www.blackhillsinfosec.com/password-spraying-outlook-web-access-how-to-gain-access-to-domain-credentials-without-being-on-a-targets-network-part-2/
[2]:https://owasp.org/www-community/attacks/Credential_stuffing