## Hypermedia API "bake off -- ToDo API Specification"

### ToDo API "spec"
Below is a series of simple Actions and Fields along with MUST, MAY, and SHOULD
references. These references are based on [RFC2119](http://tools.ietf.org/html/rfc2119)
which outlines and meaning and use of these words.

For those interested, there is also an [ALPS](http://alps.io/spec/) document
that [describes this specification](https://gist.github.com/mamund/0273c7b652a97baaedb2).

##### ACTIONS
Users MUST be able to:
- create a new to-do item
- get a list of to-do items
- get a single to-do item
- mark a to-do item complete (or incomplete)

Users SHOULD be able to:
- edit a to-do item
- assign/change the due-date of a to-do item

Users MAY be able to:
- delete a to-do item
- *send a to-do item to another user*

- get a list of category items
- get a single category item
- create a category item
- edit a category item
- assign/change the category of a to-do item
- delete a category item

- create a user account
- log in as an authenticated user
- edit the user account
- delete the user account

##### FIELDS
to-do items MUST have the following fields
- id (globally unique)
- title (name of the thing to do)

They SHOULD have:
- due-date 

They MAY have:
- notes (additional text about the item)
- category (this MAY hold more then one category value)
- useraccount (owner of the item)
- dateCreated
- dateUpdated

category items MUST have:
- id (globally unique)
- title (name of the category)

category items MAY have:
- dateCreated
- dateUpdated
- useraccount (user who created the item)

user items MUST have:
- id (globally unique)
- userName
- password

user items SHOULD have:
- givenName
- familyName

user items MAY have:
- avatarUrl
- dateCreated
- dateUpdated
- *userUrl (address of server that accepts "sent to-do items" for this user)*


Example Todo API

![](https://ertk8a-ch3302.files.1drv.com/y2pZaxeeQyYvhYA-y3JYH4OoDhbJNuGfd3UqriYk3hsnAjtXO5n9riZjjcWaAikzwNZ87XIjdCpyq7H6GnzBFWgOKKQRF6A8CgLPVeBqsOFc18/TodoAPIExample.png?psid=1)