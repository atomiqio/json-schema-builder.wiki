Usage
=====

JavaScript

    var json = require('json-schema-builder');

EcmaScript 6

    import * as json from 'json-schema-builder';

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

### type

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor79)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/type.json)

#### Integer type matches integers

Schema

    "schema": {"type": "integer"}

API

    var schema = json.schema().integer();

#### Multiple types can be specified in an array

Schema

    "schema": {"type": ["integer", "string"]}

API

    var schema = json.schema().type(['integer', 'string']);

### allOf

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor82)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/allOf.json)

#### allOf with base schema

Schema

```
"schema": {
	"properties": {"bar": {"type": "integer"}},
	"required": ["bar"],
	"allOf" : [
		{
			"properties": {
				"foo": {"type": "string"}
			},
			"required": ["foo"]
		},
		{
			"properties": {
				"baz": {"type": "null"}
			},
			"required": ["baz"]
		}
	]
}
```

API

```
var schema = json.schema()
              .property('bar', json.integer(), true)
              .allOf([
                json.schema().property('foo', json.string(), true),
                json.schema().property('baz', json.null(), true)]);
```

Validation for object types
----------------------------


Validation for numeric types
----------------------------



Validation for string types
---------------------------



Validation for array types
--------------------------




