Usage
=====

JavaScript

    var json = require('json-schema-builder');

EcmaScript 6

    import * as json from 'json-schema-builder');

Validation for any instance type
--------------------------------

### enum

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor76)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/enum.json)

#### Simple enum validation

Schema

    "schema": {"enum": [1, 2, 3]}

API

    var schema = json.schema().enum([1, 2, 3]);

Validation for object types
----------------------------


Validation for numeric types
----------------------------



Validation for string types
---------------------------



Validation for array types
--------------------------




