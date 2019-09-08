# Table

An `etable.Table` is essentially just a slice of `etensor.Tensor` columns, where the rows are the outer-most dimension of the Tensor (i.e., the first dimension for RowMajor).

* Summary -- read info here: [etable](https://godoc.org/github.com/emer/etable/etable)
* Table type docs: [Table](https://godoc.org/github.com/emer/etable/etable#Table)

# Schema

A good way to make a new Table is using a [Schema](https://godoc.org/github.com/emer/etable/etable#Schema) which is just a slice of [Column](https://godoc.org/github.com/emer/etable/etable#Column)'s that specify key properties of each column.
