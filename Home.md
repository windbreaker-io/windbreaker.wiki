# Windbreaker is cool

## Rabbit message schemas

```javascript
{
  "$schema": "http://json-schema.org/draft-06/schema#",
  "title": "dependency-message",
  "description": "JSON Schema for dependencies sent over RabbitMQ",
  "type": "object",
  "properties": {
    "name": {
      "description": "Name of the package",
      "type": "string"
    },
    "version": {
      "description": "Version of the package",
      "type": "string"
    }
  },
  "required": ["name", "version"]
}
```