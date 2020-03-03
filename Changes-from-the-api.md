This document lists the differences between the api from the server and the front-end api.

Timeline. Everything that the timeline has and shows is not in the server.
Movements has the following structure:
* Description(string)
* ShortDescription(string)
* userList(array)
* id(string)
Differences: Interval is missing as well as leaders and subscribed

User has the following structure
id(string)
email (string)
_token(string)
tokenExpirationDate(Date)

Besides the id which is a number not a string there is no other similarities.

Except this I currently don't store anything else in the server
