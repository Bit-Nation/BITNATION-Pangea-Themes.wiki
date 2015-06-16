# Coding Standards

## Target Devices

The BITNATION Pangea client is targeted to run on a wide variety of devices, so it is important to us that we avoid excluding any user demographic where possible. To this end, any developer working on the platform should use their due diligence to ensure within reasonable doubt that the code they write will perform properly on even low-end, legacy smartphones or other similar devices.

## Javascript Standards

### Naming Conventions

It is suggested that when contributing to BITNATION Pangea development, that the developer sticks to coding conventions used in the file the are modifying. Where this is not possible (e.g., the developer is writing a totally new file), the following conventions should be used:

Variables and object methods should be named using lower [camelCase](https://en.wikipedia.org/wiki/CamelCase). this means that the variable name will always start with a lower case letter or _ followed by a lower case letter.

Object definitions should be named using upper CamelCase, which is sometimes otherwise known as PascalCase. This means that the first character will always be an upper case letter. The _ prefix should generally not be used 

Constants should generally be named using UPPER_CASE, using _ as the word delimiter.

### Coding Style

All code that is submitted as a [Pull Request](https://help.github.com/articles/using-pull-requests/) should be passed through [JSHint](http://jshint.com/).