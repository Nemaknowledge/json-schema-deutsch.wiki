type: "string"
==============

Beschreibt einen String.

```json
{
	"type": "string"
}
```
> OK: "Hallo Welt"

> OK: ""

> ERR: 42

## minLength und maxLength
Möchte man die Länge eines Strings kontrollieren, lässt sich dies über `minLength`und `maxLength` umsetzen:

```json
{
	"type": "string",
	"minLength": 2,
	"maxLength": 3
}
```

> ERR: "A"

> OK: "AB",

> OK: "ABC",

> ERR: "ABCD"

## pattern
Über das `pattern`-Schlüsselwort lässt sich auch ein Regulärer Ausdruck für den String festlegen:

```json
{
	"type": "string",
	"pattern": "^[0-9]"
}
```

> OK: "1 Apfel"

> ERR: "Es ist 1 Apfel"

## format
Für einige Standard-Formate ist es nicht nötig ein `pattern` anzulegen:

* `"date-time"`: Ein Datumsstring nach [RFC 3339 - 5.6](http://tools.ietf.org/html/rfc3339)
* `"email"`: E-Mail-Adresse nach [RFC 5322 - 3.4.1](http://tools.ietf.org/html/rfc5322)
* `"hostname"`: Host-Name nach [RFC 1034 - 3.1](http://tools.ietf.org/html/rfc1034)
* `"ipv4"`: IPv4-Adresse nach [RFC 2673 - 3.2](http://tools.ietf.org/html/rfc2673)
* `"ivp6"`: IPv6-Adresse nach [RFC 2373 - 2.2](http://tools.ietf.org/html/rfc2373)
* `"uri"`: URI nach [RFC 2986](http://tools.ietf.org/html/rfc3986)

Manche Validatoren unterstützen noch weitere Formate, z.B. [ajv](https://github.com/epoberezkin/ajv#formats)

```json
{
	"type": "string",
	"format": "email"
}
```

> OK: "test@example.com"

> ERR: "Hallo Welt"

## Metadaten
Wie bei allen Typen können auch hier Metadaten angegeben werden:
* `title`: Bezeichnung
* `description`: Beschreibung
* `default`: Default-Wert

```json
{
	"title": "Name",
	"description": "Gibt den Namen eines Benutzers an",
	"default": "Gast",
	"type": "string"
}
```

## Enumerationen
Auch hier sind Enumerationen möglich, siehe [enum](enum.md).