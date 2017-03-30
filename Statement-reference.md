# Block statements
| Name | Parent statement | Child statements | Parameters | Mandatory properties | Other properties |
|---|---|---|---|---|---|
| `page` | none | `image`, `log`, `flash`, `text`, `link` | `identifier` | none | `title` |
| `scheme` | none | scheme statement | `identifier` | none | none |
| `log` | `page` | log statement | `logName`| `colors` | none|

# Statements
| Name | Parent statement | Parameters | Mandatory properties | Other properties|
|---|---|---|---|---|
| `image` | `page` | `path` | none | `width`, `height`, `alt` |
| `flash` | `page` | `path` | none | `width`, `height` |
| `text` | `page` | `path` | none | none |
| `link` | `page` | `location` | none | none |

Scheme statement syntax:
<pre><i>characterName</i>: "htmlColor"</pre>

Log statement syntax:
<pre><i>characterName</i>: "message"</pre>