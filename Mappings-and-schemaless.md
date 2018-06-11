In Hyperdoc, a _schema_ is called a _mapping_, and Hyperdoc is schemaless. It means that you don't need to define a _mapping_ for your nodes beforehand. Hyperdoc will guess from your node inputs what's the _mapping_ looks like. Alternatively, if you didn't want Hyperdoc to guess the _mapping_, you would be able to declare it in advance.

# Mapping

## Model

_**Mapping**_
```typescript
mappingId: uuid
name: string
properties: {
  <<string>>: MappingPropertyType
}
```

_**MappingProperty**_
```typescript
MappingScalarProperty | MappingNestedProperty | MappingNodeProperty | MappingResourceProperty
```

_**MappingScalarProperty**_
```typescript
type: "integer" | "float" | "text" | "boolean" | "date"
mandatory: boolean
multiple: boolean
```

_**MappingNestedProperty**_
```typescript
type: "nested"
mandatory: boolean
multiple: boolean
properties: {
  <<string>>: MappingProperty
}
```

_**MappingNodeProperty**_
```typescript
type: "node"
mandatory: boolean
multiple: boolean
mapping: string
```

_**MappingResourceProperty**_
```typescript
type: "resource"
mandatory: boolean
multiple: boolean
provider: string
```

## Example

```typescript
```