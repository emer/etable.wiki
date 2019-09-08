Welcome to the `etable` wiki!

User How-To:
* Install: use standard go installation techniques -- nothing special here.  See also [emergent Install](https://github.com/emer/emergent/wiki/Install) page.
* [[Tensor]] -- Special things for tensors, including reshaping, sub-spaces.
* [[Table]] -- a `etable.Table` is essentially just a slice of `etensor.Tensor` columns, where the rows are the outer-most dimension of the Tensor (i.e., the first dimension for RowMajor).
    + [[Table Cell Access]] -- Convenient methods that access table cells
    + [[Table Index Views]] -- Powerful ways of viewing table through an extra set of indexes -- makes sorting, filtering etc very fast.
    + [[Sorting]] -- how to sort a table
    + [[Filtering]] -- how to filter a table
    + [[Splitting]] -- how to split a table into multiple subsets -- a "pivot table" -- key function for advanced analysis
    + [[Aggregating]] -- how to aggregate over table splits
* [[SimMat]] -- similarity / distance matrix computation
    + [[Metrics]] -- similarity / distance metrics

Developer Info:
* [[Design]] -- notes on overall implementation design.
