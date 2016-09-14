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