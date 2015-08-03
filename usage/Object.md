Validation for object types.

***
### maxProperties

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor54)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/maxProperties.json)

***
#### maxProperties validation

Schema

    "schema": {"maxProperties": 2}

API

    var schema = json.maxProperties(2);

***
### minProperties

* [Specification](http://json-schema.org/latest/json-schema-validation.html#anchor57)
* [Test](https://github.com/json-schema/JSON-Schema-Test-Suite/blob/develop/tests/draft4/minProperties.json)

***
#### minProperties validation

Schema

    "schema": {"minProperties": 1}

API

    var schema = json.minProperties(1);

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
var schema = json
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

    var schema = json.additionalProperties(json.boolean());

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
var schema = json
          .properties({
            foo: json.integer(),
            bar: json.string()
          });
```

*Equivalent usage:*

```
var schema = json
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
var schema = json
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

    var schema = json.dependencies({ 'bar': ['foo'] });

