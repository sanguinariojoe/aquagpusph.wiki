# Radix-Sort

This tool can sort an [Array variable](XML.Variables) of type `size_t*` (see
[the available types](XML.Variables#Type)).
For other types, please consider [the sort tool](XML.Tools.sort).
The main benefit of Radix-Sort is its scalability, i.e. `radix-sort`
is generally outperforming `sort` tool, specially for large array sizes.

The following mandatory attributes should be set:

- `in`: The Array to be sorted
- `perm`: The permutations to sort indexes
- `inv_perm`: The permutations to unsort indexes

This tool is internally used by [the Link-List tool](XML.Tools.link-list) if
the `sorter` attribute is set as `radix-sort`.

Following an example of a `radix-sort` tool XML element:

```
<Tool action="insert" before="some marker" name="size_t sorter" type="radix-sort" in="ihoc" perm="id_sorted" inv_perm="id_unsorted" />
```
