# Considerations for the time coordinate in CF

In the CF metadata conventions, time coordinates are represented in the:

"[time_delta] since [epoch]" form, e.g. `units="days since 1990-01-01T00:00:00"`

where `time delta` is a unit of time duration, and `epoch` is a date and time in the appropriate calendar.

See: https://cfconventions.org/Data/cf-conventions/cf-conventions-1.13/cf-conventions.html#time-coordinate

[NOTE: this should be replaced with a link the latest release, if there is a URL for that]

There are a number of rules and recommendations laid out in the CF docs -- this doc provides some more discussion about the details.

## Considerations when setting up a time coordinate

In the representation, there are a number of choices to be made:

 * What "time delta" to use -- days, hours, seconds ....
 * What epoch to be used
 * What data type to be used.

These are not independent choices -- the implications of each choice affect the others.

Note: It is often a good idea to use a form that is similar to how the original data are stored / computed / collected.
That is, if a model is using seconds since 1970-01-01, then that's a good option.

### Choice of time_delta

CF does not allow `years` or `months`, as they are not uniquely defined. But `days`, `hours`, `seconds` and sometimes even `milliseconds` are common choices.

If there is not an obvious choice guided by the original source, it is a good idea to use a unit that captures the precision of the data -- e.g. if the data are precise to the second, use seconds.

NOTE: One assumption in CF is that units can be losslessly converted between physically equivalent units without changing their meaning.
Thus, while the choice of `days` (particularly integer days) may convey the impression of low precision, and `seconds` has a higher precision, that is not necessarily the case -- `days` may be converted to 86400s -- end users may never know how it was originally encoded.

### Choice of epoch

CF can essentially use any epoch that is within the range of the calendar chosen. However, there are a few considerations, particualry if a limited precision data type is chosen, to make sure the date range required can be accurately captured.

Common choices include:

- a standard epoch, such as 1970-01-01 or 1958-01-01
- The start of the data in question
- The start of the year of the data
- The start of a model run

Any of these are fine, as long as data type supports the dat ramge required

### Choice of data type

CF is a standard for netcdf files and compatible formats -- these formats allow the use of multiple data types (e.g. integers, floating point) of various precisions.

In most CF variables the data type is selected to fit the data source -- but time is a special case with its own considerations.

#### floating point vs integer types

When considering a float type versus an integer type -- "floating point is hard!" (paraphrased from William Kahan)

There are very aspects of floating point out there that confuse folks not fully familiar with numerical analysis. So for this discussion a bit of terminology is introduced:

The question is not whether we should store a time coordinate as a real number or integer in the mathematical sense, but rather, whether the time coordinate should be stored in a
[floating point](https://en.wikipedia.org/wiki/Floating-point_arithmetic)
or
[fixed point](https://en.wikipedia.org/wiki/Fixed-point_arithmetic)
type.

A fixed point type is a data type that has a fixed precision (e.g. same number of decimal places), whereas a floating point type the precision varies with the magnitude of the number.

Using integer seconds, or microseconds, etc. is really a version of fixed point -- not "integer" per say (the computer type is integer, but not the meaning). It is a way to clearly define the precision -- fraction of hours, for example.

Time is really a continuum -- representable by a real number. But floating point data types are not a more accurate representation of the real number line than fixed point numbers, and I argue that they are a less accurate way in this particular use case.

The power of floating point, and why it's so useful, is that it stores a given precision in the mantissa, separate from the exponent --
so regardless of the order of magnitude of your values, you get the same amount of *relative* precision (i.e. significant figures).

But that is also the downside -- the level of precision depends on the order of magnitude of the number (in the numerical analysis world, this is what leads to loss of precision due to catastrophic cancellation).

In a CF-style time coordinate this is really bad, as the order of magnitude of the value can vary a lot within one variable:

`days since an_epoch`

Will have far more precision near the epoch than far from it. If you combine using a floating point type with either a long time series (e.g. climate data) or use an epoch that is far from your data (folks often use 1970 or 1958 for various reasons) then there can be real problems with the precision.

However, if you use an integer type and a unit that reflects your desired level of precision (second, millisecond) then you will get exactly the same precision regardless of how long the time series is, or what epoch is chosen.

Note that resolution is different than precision -- for example, a model may output every hour (resolution) but the timestamps should be precise to the second (or finer!).
This is particularly important when the values are converted to another type or unit -- for a 25 year model run, there may be no practical difference between 12:00:13 and 12:00:00, but it can make a mess of the computation. Why throw away that precision if you don't need to?

#### What about double?

The introduction of the `double` (aka REAL64) type (a LONG time ago!) swept a great deal of floating point issues under the rug -- who cares if I lose half my digits when there are 15 to work with?
And that applies here -- with a double, you can get second-level precision for over 280 million years. So for practical purposes, any use of CF can use a double and get second precision (or millisecond for 280 thousand years).

But why? what you've got is a lot of wasted bits, and it's unclear which of those is meaningful.
You can store a lot of time with an unsigned int32 `seconds since` variable, and more than you'd ever need with a unsigned int64.

Many sources for the data, when writing the files, will be in *some* integer based (fixed point) data type to begin with -- why convert to double?

NOTE: many models work directly in seconds internally, and most time specific datetime types (e.g. Python `datetime`, `java.time`) store seconds, or milliseconds, or even nanoseconds as an integer type.

#### Human readability?

One reason to use a non-integer type (and large time-delta) might be human readability:

If you have data in, say, `years since some epoch`, then users can look at the numbers and they are meaningful -- 10.3235343234134 years means something to folks -- 325562978 seconds, not so much. But years is problematic anyway (given leap years, they are not a consistent unit),
so maybe days is better -- but is 3770.6709 days meaningful to most folks?
It might would make sense if you have a few days of data to use days, or a few hours to use use hours, and use an epoch near the start of the data -- but is that common?

At least a double will give you plenty of precision.

I think the case of needing directly human-readable time coordinates is pretty minimal, but there you have it.

#### Challenges with a float32 type

The problems with using a 32 bit float type has practical consequences.
An example is some model output files that did not originally use CF -- a CF-compliant time coordinate was added at the request of the community,
but it used a `float` (single precision) variable.

The result was that while the model output was hourly, when the timestamps were converted to a native datetime type, the timesteps were set to, e.g. 12:00:13, rather than 12:00:00. This was challenging, as an out of range error resulted for the results at 12:00 -- not good. The problem was that a `float` simply couldn't hold second-level precision with the epoch that was used -- practically speaking 13 seconds didn't matter in the model results, but computers are pedantic, so it caused real problems.


#### Challenges with a double type

As discussed above, the double ([IEEE float64](https://en.wikipedia.org/wiki/Double-precision_floating-point_format) ) type has enough precision for virtually any use case of CF.
And indeed, the model referenced above now used a float64.

However, there are complications / considerations:

A double type not only provided variable precision depending on magnitude, it also provides far more precision that is likely required. This is particulary a challenge when converting to another data type.

For example, the [xarray](https://xarray.dev/) library uses a native datetime type with nanosecond precision. So when it a converted float64 time variable to the native format, there would be nanoseconds infromation that was not meaningful, but was in the data. When converting back to other units, there was no way for the software to know that that level of precision wasn't meaningful, so it saved in in "nanoseconds since", which is not well supported by time libraries.

So: not enough precision is fatal, but too much precision is also problematic.


### Recommendations

#### Data Type

* float32 data type should never be used.

* First choice:

  - Store in a type that matches what the source uses -- e.g. if a model is using integer seconds, use integer seconds. If the data are in a floating point type, use that.

* Second choice:

  - An integer type that reflects the resolution (and maybe precision) of your data.

* Third choice:

- If your data would be more human readable as a double with a larger unit (e.g. hours or days), then use a double.

#### Epoch

* Use an epoch that is compatible with the data type used. If it's a low precision / low magnitude data type, use a epoch that is "close to" the data.

* Use an epoch that is meaningful, either:

  - Meaningful to the data, e.g. the start of the experiment, the start of the model run, etc.

 or

  - Meaningful to the standards: Unix time (1970), Start of UTC-TAI synchronization (1958)
