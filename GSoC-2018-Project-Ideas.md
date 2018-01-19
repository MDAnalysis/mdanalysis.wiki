<img src="https://developers.google.com/open-source/gsoc/images/gsoc2016-sun-373x373.png" title="Google Summer of Code 2017" alt="Google Summer of Code 2017" align="right"/>
A list of projects ideas for [[Google Summer of Code 2018|Google-Summer-Of-Code]].

The currently proposed projects are:

1. [[Improve distance search|GSoC-2018-Project-Ideas#improve-distance-search]]
2. [[On-the-fly trajectory transformation|GSoC-2018-Project-Ideas#on-the-fly-trajectory-transformation]]


**Or work on your own idea!** Get in contact with us to propose an idea and we will work with you to flesh it out into a full project. Raise an issue in the [Issue Tracker](/MDAnalysis/mdanalysis/issues) or contact us via the [developer Google group](http://developers.mdanalysis.org).

You can find the list of all available mentors for MDAnalysis [here](https://github.com/MDAnalysis/mdanalysis/wiki/Google-Summer-Of-Code#available-mentors).

------

# Improve distance search 

**Mentors**: Richard, Jonathan
**Intensity**: Hard

Analysis of molecular dynamics simulations typically involves calculations of based upon atoms which are spatially close to each other.  For example a radial distribution function is often only interesting up to distances of around 1.6 nm.
The naive approach to calculate this is to calculate the distance between each pair of atoms, however as the size of the system grows the number of useful pair distances decreases while the computational cost scales as N^2.

To greatly improve the efficiency of this operation, we can first decompose the total simulation volume into smaller cells.  We can then calculate the distances between atom pairs in neighbouring cells. If atoms are not in neighbouring cells we already know that the distance is to large to be interesting. A theoretical description of this algorithm can be found in [this book Appendix F](http://www.amazon.de/Understanding-Molecular-Simulation-Applications-Computational/dp/0122673514%3FSubscriptionId%3DAKIAILSHYYTFIVPWUY6Q%26tag%3Dduckduckgo-ffnt-de-21%26linkCode%3Dxm2%26camp%3D2025%26creative%3D165953%26creativeASIN%3D0122673514)

One domain decomposition algorithm is [cell grids](https://github.com/richardjgowers/cellgrid).

In this project you would integrate the cell grid algorithm into MDAnalysis. 


# On-the-fly trajectory transformation

**Mentors**: Richard, Jonathan
**Intensity**: Easy

The analysis and visualization of molecular simulation trajectories often requires to transform the raw coordinates. Such transformations can be about centering a molecule in the box, aligning a molecule, or prevent molecular complexes to be broken through the periodic box. Frequently, it is not one, but multiple transformations that must be applied to each frame. Some of these transformations are implemented in MDAnalysis, but they must be applies manually and often saved on disk before [analyses](https://www.mdanalysis.org/docs/documentation_pages/analysis_modules.html) can be used, or before the trajectory can be visualize with a third party library such as [nglview](https://github.com/arose/nglview).

The student will be asked to implement a way to declare a transformation pipeline that will be applied on-the-fly on a trajectory at reading time. And to demonstrate the feature with some usable transformations. See [issue 786](https://github.com/MDAnalysis/mdanalysis/issues/786) for the discussion on the feature.