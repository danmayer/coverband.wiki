This document is a work-in-progress. See also:

* [this section of the readme](https://github.com/danmayer/coverband?tab=readme-ov-file#interpreting-results)
* discussion [here](https://github.com/danmayer/coverband/issues/312#issuecomment-521457261).

<dl>


<dt>covered</dt>
<dd>
In various contexts you may see the terms "coverable" and "reachable", which are synonymous.

Coverband depends on ruby's coverage library which let's you know if there's any code on a line. Lines that have no code (empty or just comments) are not "reachable".

The white lines and the `end` statements in this picture are not "reachable".

![example code coverage report](https://user-images.githubusercontent.com/96786/63116863-a1965a00-bf68-11e9-98af-3a5997d25a91.png)
</dd>


</dl>