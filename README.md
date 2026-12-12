# SieveMap

**SieveMap: Training-Free Clean Static Mapping of Dynamic Scenes from Feed-Forward 4D Geometry**

SieveMap turns a monocular RGB video of a dynamic scene into a clean static point map without training or per-scene optimization. It runs a feed-forward 4D model (π⁴) once per clip and sieves every pixel before fusion: it dilates the motion prior, removes points that other views see through, keeps a point in a thin band around removed regions only if other views confirm both its depth and its colour, and filters flying pixels.

The paper is under review at IEEE Robotics and Automation Letters (RA-L).

**The code will be released upon acceptance.**
