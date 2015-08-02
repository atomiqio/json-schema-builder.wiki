Validation for string types

***
### maxLength

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor26)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/maxLength.json)

***
#### maxlength validation

Schema

    "schema": {"maxLength": 2}

API

    var schema = json.schema().maxLength(2);

***
### minLength

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor29)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/minLength.json)

***
#### minLength validation

Schema

    "schema": {"minLength": 2}

API

    var schema = json.schema().minLength(2);

***
### pattern

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor33)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/pattern.json)

***
#### pattern validation

Schema

    "schema": {"pattern": "^a*$"}

API

    var schema = json.schema().pattern('^a*$');


