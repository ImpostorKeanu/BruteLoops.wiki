Jitter objects specify how sleep times are configured. This document details the general format of the `min` and `max` values, along with supported time units. The `alert_jitter` and `max_auth_jitter` configuration parameters expect to receive a Jitter object during initialization.

# Arguments

- ```min``` - the minimum length of time to sleep (see Min/Max Format for format specification)
- ```max``` - the mximum length of time to sleep (see Min/Max Format for format specification)

# Min/Max Format

- ```min``` and ```max``` arguments are expected to be a floating point value that used as multipliers and a single letter suffix used to indicate the desired unit of time. The multiplier will be applied to the unit. Thus, two hours can be represented as ```2h``` and five minutes can be represented as ```5m```.

## Supported Time Units

- ```s``` - seconds
- ```m``` - minutes
- ```h``` - hours
- ```d``` - days

## Examples

- ```10m``` - 10 minute interval
- ```2h``` - 2 hour interval