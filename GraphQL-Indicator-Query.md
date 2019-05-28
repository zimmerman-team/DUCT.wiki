*__Query filter by accessibility__
```
{
  allIndicators(file_Accessibility: "o", first: 10) {
    edges {
      node {
        entryId
        name
      }
    }
  }
}
```