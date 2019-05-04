# etable

`etable.Table` is just a slice of `etensor` objects.  The primary functionality needed here includes:

* Basic structural management -- creating new (with `Schema`) adding / accessing cols, rows.
* Basic Database ops -- these are finite and can be methods on Table:
    + `Sort` and `SortIndex` -- `SortIndex` uses and returns []int indexes, and `Sort` calls SortIndex and returns new sorted table via NewFromIndexed (see below).  Sort takes `[]SortCol` which has column name and direction to sort (bool).
    + `Group` -- "pivot table" / "aggregation" etc -- need to research how this is done in xarray, pandas, arrow, etc -- have a baked-in enum set of agg ops, or use a function-based approach?
    + `FilterFunc` -- much more efficient to use function-based filtering than trying to operationalize everything in some struct / param stuff.
    + `Join`

## How to handle indexing

Index indirection is very important for efficiency: operations like Sort & Filter are much more efficiently done on a single index list instead of moving entire columns of data around.

However, indexing in principle permeates every single access to the underlying etensor data, and thus creates dependencies between the tensor columns and the parent table.

Thus, instead of baking indexing thoroughly into the entire Table and etensor, it is better to keep those as simple and obvious as possible, as a slice of tensors and each tensor is just that.

Then we can add the indexing as an optional argument to relevant Table operations, so that it is always clear where the index is coming from, and that it is explicitly maintained and updated under the users's control -- *this relieves the major burden of needing to track everything through the index and always maintain its integrity* -- that is the main problem of baking it in.  It is easy to track an index through a specific controlled set of operations, but doing that in general across all time is hard.

* All Table-level Data operations can take an optional []int index list.
* Sort and Filter methods that return `[]int` indexes into table (*and* take those indexes as optional args too).
* Use `RowIdx` method for accessing the first row-major index when accessing the etensor data (not too hard!) with optional idx slice.
* Method to create new Table from indexed view of other table: `NewFromIndexed` or something like that?  this is the equivalent of `Flatten` in the C++ DataTable -- do this as a last step in a set of operations to crystalize and share the result.

## Other non-core Data functionality (Analyze, Gen, etc)

* use package-level organization of different types of functionality -- definitely separate from basic Table.
* unless really necessary, simplest to just take etensor args directly for all methods that would otherwise operate on table..
* e.g., `DistMatrix` should be its own package (`distmat`), takes `src` etensor as main thing to compute on, and optional `names` etc tensors (actually should just be []string, which we can directly get from a 1D string etensor column).
* SVG, PCA etc should be strictly etensor-level (see below).

# `etensor`

Much of the numerical heavy-lifting happens at the etensor level.  Details below, but key conclusions are:

* use `gonum/floats` and `ToFloats` method on etensor for all "flat" []float64 computation -- strongly favor use of Float64 for all analysis-focused data -- Float32 will require a conversion.  Someday maybe write a floats32 version for gonum and can use that, but maybe not..

* use `gonum/mat` directly on 2D etensor elements which support mat.Matrix interface.

In general, the approach in Go (e.g., gonum) is to have a rather minimal *structural* interface api associated with the data storage itself (so it is easy to implement that api in another case), and then there are other *functional* packages that operate on that..

We can look at [Gonum](https://github.com/gonum/gonum) api to see how they’ve organized everything, and whether we can just work with their stuff or not..

* `gonum/floats` is the main “core” math api (uses optimized asm / vectorized code) — it just operates directly on []float64 — and unless there is a bug in Gide/Symbols, there is NO “Set” or “Zero” method to be found in there even!  I guess it is so trivial that you are expected to just write it yourself every time..  gonum/stats works on top of that, again on []float64.  The fact that they didn’t introduce a wrapper interface around float64 means that we can’t directly use this code on tensor objects except for the one Float64 case.  OTOH, the speed cost of such a wrapper would be high relative to operating directly.

    + We can convert any tensor into []float64 for the read-only methods: *todo*: add a `ToFloats` method that returns []float64, which can be the direct `Values` for Float64 etensor.

* `gonum/mat.Dense` is backed by the blas64 type.  It actually DOES look like there is a bug in the Pi parser, because Symbols does not show all the methods in dense_arithmetic which are actually implemented as methods on Dense for all the basic arithmetic ops etc.  This is not an interface though, just methods on a concrete type, similar to what I ended up doing on the mat32 Vec3 etc.

* most of the heavy-lifting in `gonum/mat` just copies the source to a Dense and runs it through blas anyway.  So we don't need to sweat it too much.  The basic logic is that we're going to be a lot faster than Python anyway, so who cares.. :)

## Specific cases

* Use `etensor.UpdtFloat` (rename to SetFloat) for all "InitVals" kinds of functionality, but can add a `SetZero` function for convenience.


