Q: How are overloaded constructors/functions/methods ported from JTS to JSTS?
A: As the goal is to keep the same API as JTS overloaded constructors and functions must be taken care of. I usually do it by testing arguments. An example is the constructor of jsts.geomgraph.TopologyLocation.

