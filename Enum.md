enum
=====

Strenggenommen ist `enum` kein Typ, sondern kann für alle Typen angewendet werden, aber auch komplett ohne Typ:

```json
{
	"enum": [null, 42, "Hello", true]
}
```
> OK: true

> ERR: false

> ERR: "true"

> ERR: 0

> OK: 42

> OK: null

In Verbindung mit einer Typangabe macht dies allerdings mehr Sinn:

```json
{
	"type": "string",
	"enum": ["hello", "world"]
}
```

> OK: "hello"

> OK: "world"

> ERR: ""

> ERR: 42

> ERR: "hello world"


```json
{
	"type": "number",
	"enum": [2, 4, 6, 8, 9.9]
}
```

> OK: 2

> OK: 9.9

> ERR: 0

> ERR: 42

> ERR: "hello world"