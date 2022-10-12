## Herbarium specimen preparation
Before we can scan any herbarium specimen, we need to stick on a QR code with unique identifier (UUID). This way we can be sure we are not scanning any specimen twice. It will also give us a way to quickly connect herbarium specimen with its published record when we want to use herbarium specimen for future studies.

### Get UUID QR codes from Samariddin
Samariddin can print QR codes on sticky labels, and post them or take them to your institution. Then you just pull off a label and stick it onto the specimen. Alternatively, you can generate your own QR codes, print them and stick them onto the specimens.

### Generate QR codes
[QR codes](https://ru.wikipedia.org/wiki/QR-%D0%BA%D0%BE%D0%B4) are easily machine readable images containing data. In our case we want this data to be a unique identifier that never repeats so we use [UUIDs](https://ru.wikipedia.org/wiki/UUID). A UUID is a string of characters which is guaranteed to be unique.

