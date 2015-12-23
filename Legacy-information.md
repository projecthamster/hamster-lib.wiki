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

# get_facts()

* actual lookup [function](https://github.com/projecthamster/hamster/blob/master/src/hamster/storage/db.py#L645)
 * handles normalization to `day-start`
 * collects up to including the start of the next target tay. that is if `day-start` is at 6:00 it will look up to 5:59:59 of the following day.
* [orders by start time](https://github.com/projecthamster/hamster/blob/master/src/hamster/storage/db.py#L690)
* original implementation jumps through [some loops]# (https://github.com/projecthamster/hamster/blob/master/src/hamster/storage/db.py#L705) in order to deal with empty end time. we don't have to.
* We fetch all fact which are fully in our reference frame. 
* Originaly we assumed: Fetches all facts that **end** after/at our timeframe-start (or `end` is Null) AND where **start** is at/before our timeframe-end. That means in particular that we include facts that may start or end before our timeframe as long as they intersect with out timeframe.
 *`WHERE (a.end_time >= ? OR a.end_time IS NULL) AND a.start_time <= ? (START; END)`
* About **search terms**:
 * [can be prefixed](https://github.com/projecthamster/hamster/blob/master/src/hamster/storage/db.py#L679) with `not` to reverse search!
 * matching is done against the `index`


# Fact().date
The concep of a `date` is actually rather complex in the [original](https://github.com/projecthamster/hamster/blob/master/src/hamster/storage/db.py#L715) implementation.
Most noteable there is logic there to determine multi-date Facts `Facts.date` based on which date() has the majority of its time.

# Activities.get_all()
* allows to pass a `search` argument that matches against (search)name
* originaly activity names returned are converted to lowercase ([see](https://github.com/projecthamster/hamster/blob/master/src/hamster/storage/db.py#L768))
 * However, the actual code does not indicate this, and neighter its [usage in die CLI](https://github.com/projecthamster/hamster/blob/master/src/hamster-cli#L236)
* original purpose was about *autocomplete*
* if I understand [this](https://github.com/projecthamster/hamster/blob/master/src/hamster/storage/db.py#L775) right, we only return activities associated to `Fact` instances that are `deleted=False`
* returns ordered by associated `Fact.start_date` (descending) and secondarily by `activity.name`