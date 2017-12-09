JSON Schema
============

JSON Schema ist ein Standard zur Beschreibung von JSON-Daten. Darüber hinaus gibt es diverse Tools für die Validierung von JSON-Daten mit Hilfe eines JSON Schemas sowie Tools zur Konvertierung eines JSON Schemas in Interfaces für diverse Programmiersprachen. Darüberhinaus können JSON Schemata auch zur Dokumentationszwecken genutzt werden, z.B. zur Dokumentation von APIs. Visual Studio Code bietet z.B. auch IntelliSense an, wenn für JSON-Dateien ein JSON Schema angegeben wurde.

## Aufbau
Ein JSON Schema ist an sich auch ein JSON-Dokument und kann im einfachsten Fall einfach nur ein leeres Objekt sein:

```json
{ }
```

## $schema
Um mitzuteilen, dass eine JSON-Datei auch ein JSON-Schema ist, wurde das `$schema`-Schlüsselwort eingeführt. Darüber lässt sich auch die Version des vorliegenden Schemas definieren:

```json
{
	"$schema": "http://json-schema.org/schema#"
}
```

### Versionen
* `http://json-schema.org/schema#`: Aktuelle Version der Spezifikation
* `http://json-schema.org/hyper-schema#`: JSON Schema hyperschema (aktuelle Version)
* `http://json-schema.org/draft-04/schema#`: JSON Schema Draft 4
* `http://json-schema.org/draft-04/hyper-schema#`: JSON Schema hyperschema (Draft 4)
* `http://json-schema.org/draft-03/schema#`: JSON Schema Draft 3
* `http://json-schema.org/draft-03/hyper-schema#`: JSON Schema hyperschema (Draft 3)

## id
Um auf eigene Schemata zugreifen zu können, ist es ebenfalls eine `best practice` dem Schema eine `id` zuzuweisen und hierbei eine URI unter eigener Kontrolle zu verwenden:

```json
{
	"id": "http://example.com/schemas/mein-schema.json"
}
```

## type
Über das `type`-Schlüsselwort lassen sich Datentypen angeben, die aktzeptiert werden. Soll z.B. nur ein String erlaubt werden, lässt sich dies folgendermaßen umsetzen:

```json
{
	"type": "string"
}
```

Sollen hingegen mehrere Datentypen erlaubt werden, so kann hier auch ein Array aus Datentypen übergeben werden:

```josn
{
	"type": [ "string", "integer", "null" ]
}
```

### Datentypen
JSON Schema unterstützt aktuell folgende Datentypen:

* [array](types/array.md): Liste von Werten
* [boolean](types/boolean.md): `true` oder `false`
* [integer](types/integer.md): Ganzzahlige Nummern
* [null](types/null.md): Nur `null`
* [number](types/number.md): Beliebige Zahlen
* [object](types/object.md): Objekte - `key-value`-Paare
* [string](types/string.md): Zeichenketten

Darüber hinaus lassen sich Datentypen auch kombinieren, erweitern und ausschließen, was über die Schlüsselwörter `allOf`, `anyOf`, `oneOf` und `not` realisiert werden kann.
Weitere Informationen hierzu gibt es [hier](combining-schemas.md).

### Enumerationen
Bei allen Datentypen sind auch Enumerationen mögliche, siehe [enum](types/enum.md).

