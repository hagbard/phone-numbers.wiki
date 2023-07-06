Phone Number Classifier
-----------------------

Simple, Fast, Correct; pick 3!

# Introduction

If you work with phone numbers, you have probably needed to do things like parse, validate and format them.

Phone number validation is tricky, not because phone numbers are complex data types, but because the data required to accurately validate them is large and complex. There are over 200 distinct "numbering plans" across the world and each has its own set of rules about what makes a phone number "valid".
Beyond this, you might also want to know if a phone number is "premium rate" or a "mobile number"; and each new question requires more data.

## The Current "State of the Art"

The current de-facto open source solution for working with phone numbers is Google's ["libphonenumber"](https://github.com/google/libphonenumber) library. This is a fully featured library which can do most of the things you would ever need to do with phone numbers; so why would you consider an alternative?

While `libphonenumber` has a lot of useful functionality, it also suffers from a few hard to fix issues:

*   The core functionality (parsing, validation and formatting) is all handled in a single class.
    *   This requires that metadata for all these distinct tasks be present even for cases where only one is needed.
    *   This also makes the API complex and potentially difficult for new users to understand.

*   The metadata used by the library is delivered as part of the library.
    *   Some metadata about special cases (e.g. NANPA or non-geographic regions) is encoded in the library itself, and not delivered as part of the metadata.
    *   This makes it hard to update the metadata without pushing a new version of the binary.

*   The structure of the metadata is tightly coupled to the functionality it provides.
    *   One example of this is how "as you type" formatting metadata is embedded as a sequence of progressively more complex regular expressions.
    *   This makes it hard to improve metadata structure without changing a lot of logic inside the library.

*   Phone number classification is inflexible regarding the "number types" it recognizes.
    *   The [phone number types](https://github.com/google/libphonenumber/blob/462b449c89b1da3574861e641e0f3ebd889225ec/java/libphonenumber/src/com/google/i18n/phonenumbers/PhoneNumberUtil.java#L473) defined by the library are non-orthogonal and confusing (e.g. conflating connection type and tariff).

*   Phone numbers are represented as a non-trivial protocol buffer like data structure, with esoteric internal state.
    *   Methods such as [`hasItalianLeadingZero()`](https://github.com/google/libphonenumber/blob/462b449c89b1da3574861e641e0f3ebd889225ec/java/libphonenumber/src/com/google/i18n/phonenumbers/Phonenumber.java#L97) are unintuitive and confusing.
    *   This means users of the library has to choose between using the complex data type it their business logic, or reparsing phone numbers from strings each time they are used.

Overall it seems unlikely that these issues will be fixed without a significant re-think of the problem.

## A New Approach

The `Phone Numbers` project aims to:

*   Provide simple, modular libraries which each focus on specific user-level problems.
    *   The first library will be for number validation, with formatting and parsing to follow.
    *   Users can build their own customized/simplified metadata resources and update them independently of the code.

*   Give users the ability to customize the data used (reduce size, create new attributes).
    *   Intelligent data simplification algorithms can reduce the overall size of metadata by as much as 90%, while retaining accuracy for existing numbers.
    *   Users can define their own data types, based on the underlying metadata, which are more suited to the questions they need to answer.

*   Provide an intuitive, user friendly API.
    *   Phone numbers will be primarily represented as simple, immutable types.
    *   User facing APIs will be type safe and provide an orthogonal set of functions.

*   Provide improved functionality over the existing `libphonenumber` library.
    *   Improved validation functionality means that partial numbers can be classified into the set of possible types they could be.
    *   Improved "as you type" formatting will let users prioritize formats they expect and give better feedback for invalid number entry.

*   Provide exemplar client libraries in several key languages and make it easy for contributors to provide implementations for their own languages.
    *   This will entail a comprehensive data-driven test suite.
    *   Initially the library will be provided in Java and TypeScript, with other languages to follow.