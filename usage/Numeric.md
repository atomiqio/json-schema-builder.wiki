
Validation for numeric types

***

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

