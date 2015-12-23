This page tries to collect information about all those assumptions, specifications and design decisions not actually documented in the original legacy hamster *library* to help our goal of creating an API compatible release.

# Time parsing
According to current understanding the original parser allows for the following three options:
* We get (only) a timedelta (in minutes?): - XYZ (max 3 digits)
* We get a (date)-time: HH:MM
* We get a timespan: HH:MM - HH:MM

It appears that the legacy backend raw_fact parsing originaly found in `hamster.lib.__ini__.Fact.parse_fact()` only allows to detect and process `TIME`. There seems to be no consideration for `DATE` what
so ever. 
A more comprehensive parser can be found in recent versions of `legacyy hamster-cli`.
It is also worth noting that hamster-cli's regex pattern is much nicer (using named groups) and seems less hackish.
