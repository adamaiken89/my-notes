# AG Grid

## valueGetter vs valueFormatter

- valueGetter works across the whole datasets
- will change how that field to store entirely INSIDE THE GRID

```ts
{
  valueGetter: p => {
    const { firstName, lastName } = p.data
    return `${firstName}, ${lastName}`
  }
}
```

- valueFormatter only works for a single row
- just for the data display

```ts
{
  valueFormatter: p => {
    return `Mr. ${p.value}`
  }
}
```

### ClassRules

- cellClassRules
- rowClassRules
