# Coverage Bins

A covergroup can contain one or more coverage points. A coverage point can be an integral variable or an integral expression. Each coverage point is associated with “bin”.  

Coverage-point bin associates a name and a count with a set of values or a sequence of value transitions. If the bin designates a set of values, the count is incremented every time the coverage point matches one of the values in the set. If the bin designates a sequence of value transitions, the count is incremented every time the coverage point matches the entire sequence of value transitions.

## Syntax:  

`Coverpoint_name: coverpoint variable{bins bin_name={values}}`

### Types of Bins
1. Automatic Bins or Implicit Bins
2. Explicit bins
3. bins for transitions
4. ignore_bins
5. illegal_bins


Bins can be created implicitly(automatically) or explicitly.  