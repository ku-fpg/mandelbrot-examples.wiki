Givens
======

    abs :: a -> Acc a
    rep :: Acc a -> a

       -- To simplify talking about transformations in these notes:
    dimensions = constant (Z :. width :. height)

(With some type restrictions on `abs`. See the ["Notes on types in Accelerate"](https://github.com/ku-fpg/mandelbrot-examples/wiki/Notes-on-Types-in-Accelerate) for more information on these restrictions).

Transformation
==============

Top-level
---------

    generateImage (toRGBF f) w h
      =>
    genRGBF (interpretResult (run (generate dimensions (indexing2 (abs f)))))
            w h

General Transformations
-----------------------

    abs (rep x) => x

    abs (if b then t else f)
      =>
    rep (cond (abs b) (abs t) (abs f))

    x >= y   =>   rep (abs x >=* abs y)

    x + y    =>   rep (abs x + abs y)


Recursion
---------

    f = ... f ...
      =>
    f = fix (rep . (\f' -> ... f' ...) . abs) -- Not too sure about this one...

**TODO**: Figure out how to transform this into a `while` call. Base case analysis might be necessary.

Ideas:

- A CPS transform could be applied to allow for a `break` (with similar semantics as a C-like language), then represent loops as infinite loops with breaking `cond`s. Would something like this mess up the GPU pipeline, if it could be implemented? This would also require either implementing a general lambda transformation or a transformation that specifically targets the subset of CPS code whose only form of CPS-style control flow is breaking.


If nothing else applies...
--------------------------

    abs f => abs (... {inlined f} ...)

Then try to continue with the transformation. If nothing applies again and nothing is of the form `abs f` where `f` is an identifier, then terminate. If `f` cannot be inlined, also terminate.