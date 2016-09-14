Givens
======

    abs :: a -> Acc a
    rep :: Acc a -> a

    dimensions = constant (Z :. width :. height) -- For Accelerate

(possibly with some type restrictions on `abs`)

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