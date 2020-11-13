This component of the documentation details the parameters
available to the `.launch` method of each `brute` class.

`BruteLoops.brute` contains two attack classes, `Spray`
and `Credential`, each of which receiving a
`BruteLoops.config.Config` object to set generic attack
configurations. The next step is to call `.launch` on
the brute class and this method is expected to receive
the input values that will be used during password
guessing.

# Spray

- `usernames` - A `list` of username values to be imported to the database
- `passwords` - A `list` of password values to be imported to the database
- `username_files` - A `list` of files containing newline delimited username
  values that will be imported to the database
- `password_files` - A `list` of files containing newline delimited password
  values that will be imported to the database
- `csv_delimiter` - A `string` delimiter value that is present in credentials
  and credential files.
- `credentials` - A `list` of credential values in the form of
  `<username>:<csv_delimiter>:<password>` that will be imported into the
  database
- `credential_files` - A `list` of files containing newline delimited values
  that will be imported into the database
- `credentials` - A `list` of credential values to be imported to the database

# Credential

- `csv_delimiter` - A `string` delimiter value that is present in credentials
  and credential files.
- `credentials` - A `list` of credential values in the form of
  `<username>:<csv_delimiter>:<password>` that will be imported into the
  database
- `credential_files` - A `list` of files containing newline delimited values
  that will be imported into the database