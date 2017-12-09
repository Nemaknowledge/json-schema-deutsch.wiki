type: "number"
==============

Beschreibt einen Nummer, sowohl ganzzahlig, als auch Fließkommazahlen.

```json
{
	"type": "number"
}
```
> OK: 1

> OK: 2.4

> ERR: "20"

> ERR: "Hallo Welt"

## multipleOf
Möchte man nur Zahlen, die ein Vielfaches eines bestimmten Wertes erlauben, so lässt sich dies über `multipleOf` umsetzen

```json
{
	"type": "number",
	"multipleOf": 2.5
}
```

> ERR: 1

> OK: 0,

> OK: 5,

> ERR: 3

## minimum und maximum sowie exclusiveMinimum und exclusiveMaximum
Auch der erlaubte Wertebereich lässt sich einschränken. Mit `exclusiveMinimum` und/oder `exclusiveMaximum` kann man zudem angeben, ob die Grenzen zum zulässigen Wertebereich gehören oder nicht:

```json
{
	"type": "number",
	"minimum": 1,
	"maximum": 10,
	"exclusiveMaximum": true
}
```

> OK: 1

> OK: 8

> ERR: -1

> ERR: 10

## Metadaten
Wie bei allen Typen können auch hier Metadaten angegeben werden:
* `title`: Bezeichnung
* `description`: Beschreibung
* `default`: Default-Wert

```json
{
	"title": "Score",
	"description": "Gibt den aktuellen Punktestand an",
	"default": 0,
	"type": "number"
}
```

## Enumerationen
Auch hier sind Enumerationen möglich, siehe [enum](enum.md).