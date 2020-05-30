It is possible to update instances transforms during runtime. This is done by passing through array of instances transforms and change them by desired algorithm.
Just a small example - this actor checks distance between camera and every instance, and changing their transforms by specified delta transform.

![dyn_transf](https://raw.githubusercontent.com/redcatbox/Instanced/pictures/dyn_transf.gif)