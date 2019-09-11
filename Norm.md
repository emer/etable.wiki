The `norm` package has misc helpful methods for computing norms of vectors and normalizing them.

It operates on raw slices of `[]float32` or `[]float64` for maximum generality, and skips over NaN values (missing data).

* Docs: [norm](https://godoc.org/github.com/emer/etable/norm)

# Example code

```Go
	hc := dt.ColByName("Hidden").(*etensor.Float64)
	norm.Binarize64(hc.Values, .5, 1, 0)
```


