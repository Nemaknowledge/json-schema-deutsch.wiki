type: "null"
==============

Beschreibt einen fehlenden Wert.

```json
{
	"type": "null"
}
```
> OK: null

> ERR: "null"

> ERR: false


Dieser Typ wird häufig in Zusammenhang mit anderen Typen verwendet um `Nullable`-Felder zu beschreiben:

```json
{
	"type": ["string", "null"]
}
```

> OK: "Hello World"

> OK: null

> ERR: false

## Metadaten
Wie bei allen Typen können auch hier Metadaten angegeben werden:
* `title`: Bezeichnung
* `description`: Beschreibung
* `default`: Default-Wert

```json
{
	"title": "Message",
	"description": "Begrüßungsnachricht an den Nutzer",
	"default": "Willkommen",
	"type": ["string", "null"]
}
```