Validation for array types.

***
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
