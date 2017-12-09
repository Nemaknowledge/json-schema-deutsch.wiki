Schemas kombinieren oder ausschließen
======================================

JSON Schema bietet einige Möglichkeiten, Unterschemas zu kombinieren oder auszuschließen.

Hierfür stehen folgende Schlüsselwörter zur Verfügung:
* `allOf`: Alle Unterschemas müssen erfüllt sein
* `anyOf`: Mindestens eines der Unterschemas muss erfüllt sein
* `oneOf`: Exakt ein einziges Unterschema muss erfüllt sein und nicht mehr
* `not`: Das Unterschema darf nicht erfüllt sein

## allOf
`allOf` kann grundsätzlich verwendet werden, um eine Art Vererbung in JSON Schema zu ermöglichen, aber __ACHTUNG__ das funktioniert nur, wenn in keinem der Unterschemas `"additionalProperties": false` verwendet wird!!!

```json
{
	"definitions": {
		"person": {
			"type": "object",
			"properties": {
				"name": { "type": "string" },
				"age": { "type": "integer" }
			},
			"required": ["name"]
		}
	},

	"allOf": [
		{ 
			"$ref": "#/definitions/person"
		},
		{ 
			"type": "object",
			"properties": {
				"studiengang": { "type": "string" }
			}
		}
	]
}
```

__ACHTUNG__: Mit `allOf` lassen sich aber auch Schemas erzeugen, die nie erfüllt werden können:

```json
{
	"allOf": [
		{ "type": "string" },
		{ "type": "number" }
	]
}
```

> ERR: "Geht nicht"

> ERR: 42

> ERR: "42"


## anyOf
Mindestens eines der Unterschemas muss erfüllt sein:

```json
{
	"anyOf": [
		{ "type": "string" },
		{ "type": "number" }
	]
}
```

> OK: "Hallo"

> OK: 42

> ERR: null

> ERR: { "test": "Kein String und keine Nummer" }

## oneOf
Es muss exakt eines der Unterschemas erfüllt sein, aber es dürfen nicht mehrere erfüllt sein:

```json
{
	"oneOf": [
		{ "type": "number", "multipleOf": 3 },
		{ "type": "number", "multipleOf": 5 }
	]
}
```

> OK: 6

> OK: 10

> ERR: 15

> ERR: 2


## not
Der Wert kann einen beliebigen Wert haben, solange er nicht dem Schema entspricht:

```json
{
	"not": { "type": "string" }
}
```

> OK: null

> OK: 42

> OK: { "test": "Hallo Welt" }

> ERR: "Hallo Welt"