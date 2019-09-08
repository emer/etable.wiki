Like [[Sort]], filtering operates via [IdxView](https://godoc.org/github.com/emer/etable/etable#IdxView):

* [Filter Method](https://godoc.org/github.com/emer/etable/etable#IdxView.Filter)

Example:

```Go
fidx := etable.NewIdxView(&MyTable)
nmcl := MyTable.ColByName("Name")
fidx.Filter(func(et *Table, row int) bool {
	// filter return value is for what to *keep* (=true), not exclude
	// here we keep any row with a name that contains the string "in"
	return strings.Contains(nmcl.StringVal1D(row), "in")
})
```
