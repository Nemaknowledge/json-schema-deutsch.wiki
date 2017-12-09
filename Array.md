type: "array"
==============

Beschreibt ein Array.

```json
{
	"type": "array"
}
```
> OK: [1, 2, 3]

> OK: [1, "zwei", { "value": 3 }]

> ERR: "test"

> ERR: { "value": 2 }

## items
Standardmäßig kann ein Array Werte von beliebigen Typen enthalten, möchte man diese Einschränken, so kann man dies über die Angabe des `items`-Properties umsetzen:

```json
{
	"type": "array",
	"items": {
		"type": "number"
	}
}
```

> OK: [1, 2.3, 7]

> ERR: [1, "zwei"]

### Tuples
Ein Array muss nicht zwangsläufig von einem Typ sein, bei einem Tuple möchte man evtl. dass der erste Wert vom Typ "string" ist und der zweite Wert vom Typ "number" (z.B. Straße und Hausnummer). Für diesen Zweck kann man Typen auch per Index angeben:

```json
{
	"type": "array",
	"items": [
		{ "type": "string" },
		{ "type": "number" }
	]
}
```

> OK: [ "Hauptstraße", 4 ]

> ERR: [ "Hauptstraße", "4a" ]

> OK: [ "Hauptstraße", 4, "a" ]

## additionalItems
Möchte man verhindern, dass ein Tuple zusätzliche Werte enthalten kann, so lässt sich dies über `additionalItems` umsetzen:

```json
{
	"type": "array",
	"items": [
		{ "type": "string" },
		{ "type": "number" }
	],
	"additionalItems": false
}
```

> OK: [ "Hauptstraße", 4 ]

> ERR: [ "Hauptstraße", "4a" ]

> ERR: [ "Hauptstraße", 4, "a" ]

## minItems und maxItems
Über diese Properties lässt sich die Mindest- und Maximal-Länge eines Arrays definieren:

```json
{
	"type": "array",
	"minItems": 2,
	"maxItems": 3,
	"items": {
		"type": "number"
	}
}
```

> OK: [1, 2]

> OK: [1, 2, 3]

> ERR: [1]

> ERR: [1, 2, 3, 4]


## uniqueItems
Über `uniqueItems` kann festgelegt werden, dass jeder Wert im Array nur einmal vorkommen darf:

```json
{
	"type": "array",
	"uniqueItems": true,
	"items": {
		"type": "number"
	}
}
```
> OK: []

> OK: [1, 2, 3]

> ERR: [1, 2, 2, 3]

## Metadaten
Wie bei allen Typen können auch hier Metadaten angegeben werden:
* `title`: Bezeichnung
* `description`: Beschreibung
* `default`: Default-Wert

```json
{
	"title": "Colors",
	"description": "Zur Verfügung stehende Farben",
	"default": ["red", "green", "blue"],
	"type": "array"
}
```

## Enumerationen
Auch hier sind Enumerationen möglich, siehe [enum](enum.md).