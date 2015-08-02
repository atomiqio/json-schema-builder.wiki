Contents
========

* [Usage](#usage)
* [Validation for any instance type](#validation-for-any-instance-type)
  * [enum](#enum)
  * [type](#type)
  * [allOf](#allOf)
  * [anyOf](#anyOf)
  * [oneOf](#oneOf)
  * [not](#not)
* [Validation for object types](#validation-for-object-types)
  * [maxProperties](#maxProperties)
  * [minProperties](#minProperties)
  * [required](#required)
  * [additionalProperties](#additionalProperties)
  * [properties](#properties)
  * [patternProperties](#patternProperties)
  * [dependencies](#dependencies)
* [Validation for numeric types](#validation-for-numeric-types)
  * [multipleOf](#multipleOf)
  * [maximum and exclusiveMaximum](#maximum-and-exclusivemaximum)
  * [minimum and exclusiveMinimum](#minimum-and-exclusiveminimum)
* [Validation for string types](#validation-for-string-types)
  * [maxLength](#maxLength)
  * [minLength](#minLength)
  * [pattern](#pattern)
* [Validation for array types](#validation-for-array-types)
  * [additionalItems and items](#additionalitems-and-items)
  * [maxItems](#maxItems)
  * [minItems](#minItems)
  * [uniqueItems](#uniqueItems)


***
Usage
-----

JavaScript

    var json = require('json-schema-builder');

EcmaScript 6

    import * as json from 'json-schema-builder';

The following sections correlate to the JSON Schema [validation specifications](http://json-schema.org/latest/json-schema-validation.html). For each section, there is one or more JSON Schema samples from the [JSON Schema Test Suite](https://github.com/json-schema/JSON-Schema-Test-Suite). For each sample, the equivalent builder API is demonstrated. 

***
Validation for any instance type
--------------------------------

### enum

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor76)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/enum.json)

#### Description

#### Examples

##### Simple enum validation

Schema

    "schema": {"enum": [1, 2, 3]}

API

    var schema = json.schema().enum([1, 2, 3]);

or simply

    var schema = json.schema().enum(1, 2, 3);




***
### type

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor79)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/type.json)

***
#### Integer type matches integers

Schema

    "schema": {"type": "integer"}

API

    var schema = json.schema().integer();

***
#### Specifying multiple types

Schema

    "schema": {"type": ["integer", "string"]}

API

    var schema = json.schema().type(['integer', 'string']);

***
### allOf

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor82)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/allOf.json)

***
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

***
### anyOf

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor85)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/anyOf.json)

***
#### anyOf with base schema

Schema

```
"schema": {
	"type": "string",
	"anyOf" : [
		{
			"maxLength": 2
		},
		{
			"minLength": 4
		}
	]
}
```

API

```
var schema = json.schema()
              .string()
              .anyOf([json.schema().maxLength(2), json.schema().minLength(4)]);
```

***
### oneOf

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor88)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/oneOf.json)

***
#### oneOf with base schema

Schema

```
"schema": {
	"type": "string",
	"oneOf" : [
		{
			"minLength": 2
		},
		{
			"maxLength": 4
		}
	]
}
```

API

```
var schema = json.schema()
              .string()
              .oneOf([json.schema().minLength(2), json.schema().maxLength(4)]);
```

***
### not

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor91)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/not.json)

***
#### not multiple types

Schema

```
"schema": {
	"not": {"type": ["integer", "boolean"]}
}
```

API

```
var schema = json.schema()
              .not(json.schema().type(['integer', 'boolean']));
```

***
### definitions

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor94)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/definitions.json)

***
#### valid definition

Schema

    "schema": {"$ref": "http://json-schema.org/draft-04/schema#"}

API

    var schema = json.schema().$ref('http://json-schema.org/draft-04/schema#');



***
Validation for object types
----------------------------

### maxProperties

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor54)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/maxProperties.json)

***
#### maxProperties validation

Schema

    "schema": {"maxProperties": 2}

API

    var schema = json.schema().maxProperties(2);

***
### minProperties

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor57)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/minProperties.json)

***
#### minProperties validation

Schema

    "schema": {"minProperties": 1}

API

    var schema = json.schema().minProperties(1);

***
### required

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor61)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/required.json)

***
#### required validation

Schema

```
"schema": {
	"properties": {
		"foo": {},
		"bar": {}
	},
	"required": ["foo"]
}
```

API

```
schema = json.schema()
        .property('foo', {}, true)
        .property('bar', {});
```

***
### additionalProperties

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor64)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/additionalProperties.json)

***
#### additionalProperties can exist by itself

Schema

```
"schema": {
	"additionalProperties": {"type": "boolean"}
}
```

API

```
var schema = json.schema()
						 .additionalProperties(json.schema().boolean());
```

***
### properties

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor64)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/properties.json)

***
#### object properties validation

Schema

```
"schema": {
	"properties": {
		"foo": {"type": "integer"},
		"bar": {"type": "string"}
	}
}
```

API

```
var schema = json.schema()
          .properties({
            foo: json.integer(),
            bar: json.string()
          });
```

*Equivalent usage:*

```
var schema = json.schema()
              .property('foo', json.integer())
              .property('bar', json.string());
```

***
### patternProperties

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor64)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/patternProperties.json)

***
#### multiple simultaneous patternProperties are validated

Schema

```
"schema": {
	"patternProperties": {
		"a*": {"type": "integer"},
		"aaa*": {"maximum": 20}
	}
}
```

API

```
var schema = json.schema()
              .patternProperty('a*', json.integer())
              .patternProperty('aaa*', json.maximum(20));
```

***
### dependencies

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor70)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/dependencies.json)

***
#### dependencies validation

Schema

```
"schema": {
	"dependencies": {"bar": ["foo"]}
}
```

API

```
var schema = json.schema()
              .dependencies({ 'bar': ['foo'] });
```

***
Validation for numeric types
----------------------------

### multipleOf

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor14)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/multipleOf.json)

***
#### multipleOf number validation

Schema

    "schema": {"multipleOf": 1.5}

API

    var schema = json.schema().multipleOf(1.5);

***
### maximum and exclusiveMaximum

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor17)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/maximum.json)

***
#### maximum with exclusiveMaximum validation

Schema

```
"schema": {
	"maximum": 3.0,
	"exclusiveMaximum": true
}
```

API

```
var schema = json.schema()
              .maximum(3.0)
              .exclusiveMaximum(true);
```

***
### minimum and exclusiveMinimum

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor21)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/minimum.json)

***
#### minimum with exclusiveMinimum

Schema

```
"schema": {
	"minimum": 1.1,
	"exclusiveMinimum": true
}
```

API

```
var schema = json.schema()
              .minimum(1.1)
              .exclusiveMinimum(true);
```

***
Validation for string types
---------------------------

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




***
Validation for array types
--------------------------

### additionalItems and items

* [Specificaton](http://json-schema.org/latest/json-schema-validation.html#anchor37)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/additionalItems.json)

***
#### additionalItems as schema

Schema

```
"schema": {
	"items": [{}],
	"additionalItems": {"type": "integer"}
}
```

API

```
var schema = json.schema()
            .items([json.schema()])
            .additionalItems(json.schema().integer());
```

***
### maxItems

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor42)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/maxItems.json)

***
#### maxItems validation

Schema

    "schema": {"maxItems": 2}

API

    var schema = json.schema().maxItems(2);

***
### minItems

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor45)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/minItems.json)

***
#### minItems validation

Schema

    "schema": {"minItems": 1}

API

    var schema = json.schema().minItems(1);

***
### uniqueItems

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor49)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/uniqueItems.json)

***
#### uniqueItems validation

Schema

    "schema": {"uniqueItems": true}

API

    var schema = json.schema().uniqueItems(true);
