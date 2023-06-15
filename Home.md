Phone Number Classifier
-----------------------

Simple, Fast, Correct; pick 3!


# Introduction

If you work with phone numbers, you have probably needed to do things like parse, validate and format them.

Phone number validation is tricky, not because phone numbers are complex data types, but because the data required to accurately validate them is complex. There are over 200 distinct "numbering plans" across the world and each has its own set of rules about what makes a phone number "valid".

Beyond this, you might also want to know if a phone number is "premium rate" or a "mobile number", or how it is formatted; and each new question requires more data.

## The Current "State of the Art"

The current de-facto open source solution for working with phone numbers is Google's ["libphonenumber"](https://github.com/google/libphonenumber) library. This is a fully featured library which can do most of the things you would ever need with phone numbers.

However, using `libphonenumber` can be complicated and unintuitive. Its data types and metadata format are somewhere esoteric, and using the library can be slow due to the heavy use of very complex regular expressions.

It also has the downside that even the simplest validation operation (e.g. "is this a valid French phone number") requires all the data for parsing, type specific validation and formatting to be present, and this results in a fairly monolithic API. It can also be awkward to use because the data type used to represent a phone number is non-trivial.

However, given the complexity of the problem domain, it's still impressive that this library exists at all. Managing the metadata for hundreds of numbering plans is no small task!

## A New Approach

The `Phone Numbers` project aims.