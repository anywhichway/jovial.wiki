# Extending JOVIAL

JOVAIL can be extended by two means:

1. Adding RegExp patterns to extend the `Validator.type` property using keys by the same name at the type you wish to add. If there are sub-types, you can use dot notation and sub-keys in the extension. If you do this, be sure to provide a default. The current type validations are created this way:

```
Validator.type = {
		tel: {
			default: /^[01]?[- .]?\(?[2-9]\d{2}\)?[- .]?\d{3}[- .]?\d{4}$/,
			us: /^[01]?[- .]?\(?[2-9]\d{2}\)?[- .]?\d{3}[- .]?\d{4}$/
		}, // will validate type='tel' and type='tel.us'
		SSN: /^\d{3}-\d{2}-\d{4}$/
		...
	}
```

You can add patterns from outside the source code through direct assignment, e.g.

```
Validator.type.<type name> = RegExp;
```

2. Adding methods to the Validator class by the same name as the constraint desired and providing an optional error type. For example, the constraints 'between' and 'min' and 'max' are implemented as:

```
Validator.validation.between = function(between,value) {
		between.sort(function(a,b) { return a - b; });
		var min = between[0];
		var max = between[between.length-1];
		return value>=min && value<=max;
}
Validator.validation.between.onError = RangeError;

Validator.validation.min = function(min,value) {
		return value>=min;
}
Validator.validation.min.onError = RangeError;

Validator.validation.max = function(max,value) {
		return value<=max;
}
Validator.validation.max.onError = RangeError;
```

Using the above, we can extend the Person example as follows:

```
function Person() { }
var validator = new Validator({name: 
										{type: 'string'}, 
									age:
										{type: 'number', min: 0, max: 110}}});
Person = validator.bind(Person);
var instance = new Person();
instance.age = 120; // throws {object:...,errors:{age:{value:120,max:{constraint:110,error:[RangeError]}}}}
```

or

```
function Person() { }
var validator = new Validator({name: 
										{type: 'string'}, 
									age:
										{type: 'number', between: [0,110]}});
Person = validator.bind(Person);
var instance = new Person();
instance.age = 120; // throws {object:...,errors:{age:{value:120,between:{constraint:[0,110],error:[RangeError]}}}}
```
