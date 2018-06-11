In Hyperdoc, a _schema_ is called a _mapping_, and Hyperdoc is schemaless. It means that you don't need to define a _mapping_ for your nodes beforehand. Hyperdoc will guess from your node inputs what's the _mapping_ looks like. Alternatively, if you didn't want Hyperdoc to guess the _mapping_, you would be able to declare it in advance.

# Mapping

## Model

_**Mapping**_
```typescript
{
  mappingId: <<uuid>>,
  name: <<string>>,
  properties: {
    <<string>>: <<MappingPropertyType>>
  }
}
```

_**MappingProperty**_
```typescript
<<MappingScalarProperty | MappingNestedProperty | MappingNodeProperty | MappingResourceProperty>>
```

_**MappingScalarProperty**_
```typescript
{
  type: <<"integer" | "float" | "text" | "boolean" | "date">>,
  mandatory: <<boolean>>,
  multiple: <<boolean>>
}
```

_**MappingNestedProperty**_
```typescript
{
  type: "nested",
  mandatory: <<boolean>>,
  multiple: <<boolean>>,
  properties: {
    <<string>>: <<MappingProperty>>
  }
}
```

_**MappingNodeProperty**_
```typescript
{
  type: "node",
  mandatory: <<boolean>>,
  multiple: <<boolean>>,
  mapping: <<string>>
}
```

_**MappingResourceProperty**_
```typescript
{
  type: "resource",
  mandatory: <<boolean>>,
  multiple: <<boolean>>,
  provider: <<string>>
}
```

## Example

_**Movie**_
```typescript
{
  mappingId: "8b12e15b-8b83-4cd9-8a59-d86142dc3789",
  name: "movie",
  properties: {
    title: {
      type: "string",
      mandatory: true,
      multiple: false
    },
    year: {
      type: "date",
      mandatory: true,
      multiple: false
    },
    director: {
      type: "node",
      mandatory: true,
      multiple: false,
      mapping: "director"
    },
    cast: {
      type: "node",
      mandatory: false,
      multiple: true,
      mapping: "moviecast"
    }
  }
```

_**Director**_
```typescript
{
  mappingId: "4572dda7-13cd-4271-b43f-1e43c41d1f37",
  name: "director",
  properties: {
    name: {
      type: "string",
      mandatory: true,
      multiple: false
    }
  }
}
```

_**MovieCast**_
```typescript
{
  mappingId: "d3815a31-d013-423c-b3cd-63792bb7eda0",
  name: "moviecast",
  properties: {
    actor: {
      type: "node",
      mandatory: true,
      multiple: false,
      mapping: "actor"
    },
    roles: {
      type: "string",
      mandatory: true,
      multiple: true
    }
  }
```

_**Actor**_
```typescript
{
  mappingId: "8311f991-c459-43ec-b28f-ce25174db9d1",
  name: "actor",
  properties: {
    name: {
      type: "string",
      mandatory: true,
      multiple: false
    },
    birthDay: {
      type: "date",
      mandatory: false,
      multiple: false
    }
  }
}
```