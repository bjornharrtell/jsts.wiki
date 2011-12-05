===
FAQ
===

Generic
=======

:Q: What is the current progress status?
:A: The ported code is based on JTS trunk r405 or newer (1.11+). See the table below for status per namespace.
============================= ==================================================================
algorithm.*                   75%
geom.*                        75% (require full operation.* port)
geomgraph.*                   90%
index.*                       75% (bintree, chain, kdtree, quadtree and strtree)
io.*                          100% (only WKT)
noding.*                      75%
operation.*                   100%
operation.buffer.*            100% (known bugs remain with complex geometries)
operation.distance.*          100%
operation.linemerge.*         0%
operation.overlay.*           100% (known bugs remain complex area-area or area-line overlays)
operation.polygonize.*        0%
operation.predicate.*         0%
operation.relate.*            100%
operation.union.*             100%
operation.valid.*             0%
planargraph.*                 50%
precision.*                   0%
shape.*                       0%
simplify.*                    10%
triangulate.*                 50%
util.*                        50%
============================= ==================================================================

:Q: What are the browser requirements?
:A: Unknown at this time. The JavaScript ES5 Array methods every, forEach, map and reduce are required. If these are missing in the target browser they can be implemented as extensions using JavaScript ES3 but this compatibility layer is not currently included.

:Q: Which version of OpenLayers is supported?
:A: Target version is OpenLayers 2.11

:Q: Why can't I use jsts.geom.Point in OpenLayers and OpenLayers.Geometry.Point in JSTS?
:A: There is no corresponding OpenLayers class to jsts.geom.Point. OpenLayers.Geometry.Point corresponds to jsts.geom.Coordinate. jsts.geom.Point has in internal coordinate which should be accessed with getCoordinate. Merging Coordinate and Point was considered but ruled out as causing more problems than it would solve. If you have an instance of OpenLayers.Geometry.Point and want to use it for JSTS geometry operations you will have to create an instance of jsts.geom.Point from it.

:Q: Why can't I use OpenLayers.Geometry.Collection in JSTS?
:A: The Collection class in OpenLayers is used as a base for most geometry classes in OpenLayers which is different from the the GeometryCollection class in JSTS. If you have an instance of OpenLayers.Geometry.Collection and want to use it for JSTS geometry operations you will have to create an instance of jsts.geom.GeometryCollection from it.

Development
===========

:Q: Can you outline the process of porting a Java class?
:A: The best example is to look at some of the already ported code but the general process is to cut and paste the complete Java-code, create the constructor as a fully qualified JavaScript function, prepend each method with the fully qualified prototype of the constructor, move argument types into jsdocs comments and prepend member variables with "this". Note that additional work is almost always required because of Java/JavaScript differences.

110807: I now prefer to wrap the class in a anonymous function and aliasing the referenced symbols so that you don't have to fully qualify everything. See for example the source for SinglePassNoder_.

:Q: What conventions should be followed for JSDocs comments?
:A: Use whatever jsdoc-toolkit_ allows/requires, since it's used to generate the API docs.

110807: Also refer to the `Google JavaScript Style Guide`_ which provides a sensible type description system.

:Q: How should test cases be handled?
:A: JSTS uses the Jasmine_ framework for JavaScript BDD. Existing testcases live in /test/spec/jsts and the testrunner is a singe html page called SpecRunner.html. Some testcases are describing and testing an isolated class, others are testing functionality combined by multiple classes. Note that a few tests uses AJAX to fetch test data in xml that originates from the original JTS project which means that the testrunner must be run on a webserver to allow the browser to make the AJAX requests.

:Q: How should overloaded constructors/functions/methods be ported?
:A: As the goal is to keep the same API as JTS overloaded constructors and methods must be taken care of by testing the arguments. An example is the constructor of jsts.geomgraph.TopologyLocation. If multiple overloaded methods can't be implemented trivially in one method the current recommendation is to enumerate the methods with logic to call the correct implementation in the original named method.

:Q: How should collection classes be ported?
:A: Lists or Sets can at most times be replaced by standard JavaScript arrays. HashMap can be replaces by standard JavaScript objects. TreeMap can handles as with HashMap with sorting on element access. Iterator loops should be replaced by standard for loops on arrays.

110807: I now think it was a mistake to replace every ArrayList, HashMap and TreeMap with generic JavaScript constructs, at least where it's part of well used public API and because it requires more changes when porting. I've now ported part of java.util classes and prefer to use them at most times, see javascript.util_.

:Q: Why aren't multigeom classes instanceof jsts.geom.GeometryCollection?
:A: Instanceof cannot identify additional classes inherited by multiple inheritance with OpenLayers, but they do inherit from jsts.geom.GeometryCollection.

:Q: How should inheritance and multiple inheritance be implemented?
:A: Example code:

::

 Parent = function();
 Child = function();
 Child.prototype = new Parent();
 Child.constructor = Child

The above is used to follow Google style guide and allow Eclipse to pick up the prototype in it's outline and intellisense.

See more detailed explanation in `OOP in Javascript`_.

For multiple inheritance OpenLayers.inherit is used (documented in the OpenLayers source).

.. _Google JavaScript Style Guide: http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml
.. _SinglePassNoder: https://github.com/bjornharrtell/jsts/blob/master/src/jsts/noding/SinglePassNoder.js
.. _jsdoc-toolkit. http://code.google.com/p/jsdoc-toolkit
.. _Jasmine: http://pivotal.github.com/jasmine
.. _OOP in Javascript: http://www.coolpage.com/developer/javascript/Correct%20OOP%20for%20Javascript.html
.. _javascript.util: https://github.com/bjornharrtell/javascript.util