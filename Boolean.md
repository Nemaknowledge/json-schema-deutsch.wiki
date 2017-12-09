type: "boolean"
==============

Beschreibt einen boolschen Wert, also nur `true` oder `false`.

```json
{
	"type": "boolean"
}
```
> OK: true

> OK: false

> ERR: "true"

> ERR: 0


## Metadaten
Wie bei allen Typen können auch hier Metadaten angegeben werden:
* `title`: Bezeichnung
* `description`: Beschreibung
* `default`: Default-Wert

```json
{
	"title": "IsActive",
	"description": "Gibt an, ob der Nutzer gerade Aktiv ist",
	"default": false,
	"type": "boolean"
}
```

## Enumerationen
Auch hier sind Enumerationen möglich, siehe [enum](enum.md).