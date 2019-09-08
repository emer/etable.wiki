The [etview](https://godoc.org/github.com/emer/etable/etview) package provides GUI views of [[Tensor]], [[Table]], and [[SimMat]] data structures, using the [GoGi](https://godoc.org/github.com/goki/gi) GUI system.

These views are automatically registered using the GoGi `ValueView` framework, so if you add the following **critical** import to your code somewhere, you'll automatically get these views showing up for the associated etable types.

```Go
import (
	_ "github.com/emer/etable/etview" // include to get gui views
)
```
