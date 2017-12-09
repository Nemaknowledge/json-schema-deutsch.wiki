type: "object"
==============

Beschreibt ein Objekt. Ein Objekt ist eine Sammlung aus `keys` und `values`, wobei der `key` immer ein String ist.

```json
{
	"type": "object"
}
```
> OK: { "key": "value" }

> OK: { "key1": "value1", "key2": "value2 }

> OK: { }

> ERR: { 1: "test" }

> ERR: "Hello World"

> ERR: [1, 2, 3]

## properties
Mit `properties` lassen sich die einzelnen Properties eines Objekts definieren. `properties` ist dabei selbst ein Objekt, wobei die Keys den Namen des Properties angeben und die Values ein JSON-Schema für den Wert angeben:

```json
{
	"type": "object",
	"properties": {
		"name": { "type": "string" },
		"type": { "type": "string", "enum": [ "user", "admin" ]}
	}
}
```

> OK: {}

> OK: { "name": "Max Mustermann", "type": "user" }

> OK: { "name": "Max Mustermann", "type": "user", "gender": "male" }

> ERR: { "hello": "world" }

> ERR: { "name": "Max Mustermann", "type": "guest" }

## additionalProperties
Standardmäßig sind beliebige weitere Properties in einem Objekt erlaubt, mit `additionalProperties` lässt sich dies unterbinden:

```json
{
	"type": "object",
	"properties": {
		"name": { "type": "string" },
		"type": { "type": "string", "enum": [ "user", "admin" ]}
	},
	"additionalProperties": false
}
```

> OK: {}

> OK: { "name": "Max Mustermann", "type": "user" }

> ERR: { "name": "Max Mustermann", "type": "user", "gender": "male" }


Wenn `additionalProperties` ein Objekt ist, werden alle zusätzlichen Properties nach diesem Schema validiert:

```json
{
	"type": "object",
	"properties": {
		"name": { "type": "string" },
		"type": { "type": "string", "enum": [ "user", "admin" ]}
	},
	"additionalProperties": { "type": "string" }
}
```

> OK: {}

> OK: { "name": "Max Mustermann", "type": "user" }

> OK: { "name": "Max Mustermann", "type": "user", "gender": "male" }

> ERR: { "name": "Max Mustermann", "type": "user", "age": 30 }


## required
Standardmäßig ist keines der Properties ein Pflichtfeld, dies lässt sich über `required` ändern, indem hier ein Array mit allen Pflichtfeldern angegeben wird:


```json
{
	"type": "object",
	"properties": {
		"name": { "type": "string" },
		"type": { "type": "string", "enum": [ "user", "admin" ]},
		"age": { "type": "integer" }
	},
	"required": ["name", "type"]
}
```
> ERR: {}

> OK: { "name": "Max Mustermann" }

> OK: { "name": "Max Mustermann", "type": "user" }

> OK: { "name": "Max Mustermann", "type": "user", "gender": "male" }

> OK: { "name": "Max Mustermann", "type": "user", "age": 30 }


## minProperties und maxProperties
Auch die Anzahl der Properties lässt sich kontrollieren:

```json
{
	"type": "object",
	"minProperties": 2,
	"maxProperties": 3
}
```
> ERR: { }

> ERR: { "name": "Max Mustermann" }

> OK: { "name": "Max Mustermann", "age": 30 }

> ERR: { "name": "Max Mustermann", "age": 30, "gender": "male", "admin": false }


## dependencies
Abhängigkeiten zwischen Properties lassen sich über `dependencies` definieren. Im folgenden Beispiel muss eine E-Mail-Adresse angegeben sein, wenn ein Property "username" vorhanden ist:

```json
{
	"type": "object",
	"properties": {
		"username": { "type": "string" },
		"email": { "type": "string", "format": "email" },
		"type": { "type": "string", "enum": ["admin", "user", "guest" ]}
	},
	"dependencies": {
		"username": [ "email" ]
	}
}
```

> OK: { }

> OK: { "type": "guest" }

> ERR: { "username": "Max", "type": "admin" }

> OK: { "username": "Max", "type": "admin", "email": "max@mustermann.de" }


## patternProperties
Möchte man dass ein Propertyname ein bestimmtes Format hat, so kann man dafür Reguläre Ausdrücke angeben. Dies kann auch in zusammenhang mit `additionalProperties` genutzt werden. Im folgenden Beispiel sollen Properties, die mit "S_" anfangen vom Typ String sein und die, die mit "I_" anfangen, sollen vom Typ Integer sein:

```json
{
	"type": "object",
	"patternProperties": {
		"^S_": { "type": "string" },
		"^I_": { "type": "integer" }
	},
	"additionalProperties": false
}
```

> ERR: { }

> OK: { "I_Test": 5 }

> OK: { "S_Test": "Hallo Welt" }

> OK: { "I_Test": 5, "S_Test": "Hallo Welt" }

> ERR: { "I_Test": "Hallo Welt" }

## Metadaten
Wie bei allen Typen können auch hier Metadaten angegeben werden:
* `title`: Bezeichnung
* `description`: Beschreibung
* `default`: Default-Wert

```json
{
	"title": "User",
	"description": "Beschreibt einen Benutzer",
	"default": {
		"name": "Gast",
		"type": "guest",
		"isAdmin": false
	},
	"type": "object"
}
```

## Enumerationen
Auch hier sind Enumerationen möglich, siehe [enum](enum.md).