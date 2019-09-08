# Table Cell Access

A `cell` in an `etable.Table` is the data at one row of a given column.

There are `float64`, `string` and `Tensor` cell accessor methods to read and write to cells:

* Read methods starting at [CellFloat](https://godoc.org/github.com/emer/etable/etable#Table.CellFloat)
* Set methods starting at [SetCellFloat](https://godoc.org/github.com/emer/etable/etable#Table.SetCellFloat)

The `Tensor` versions return a `SubSpace` of the column tensor -- see [[Tensors]] for more info.
