# Sort

This tool can sort an [Array variable](XML.Variables) of arbitrary type (see
[the available types](XML.Variables#Type)).
In general, for variables of type `size_t*` the
[the radix-sort tool](XML.Tools.radix-sort) is recommended instead.

The following mandatory attributes should be set:

- `in`: The Array to be sorted
- `perm`: The permutations to sort indexes
- `inv_perm`: The permutations to unsort indexes

This tool is internally used by [the Link-List tool](XML.Tools.link-list) if
the `sorter` attribute is set as `sort`.

Following an example of a `sort` tool XML element:

```
<Tool action="insert" before="some marker" name="sorter" type="sort" in="rho" perm="id_sorted" inv_perm="id_unsorted" />
```
