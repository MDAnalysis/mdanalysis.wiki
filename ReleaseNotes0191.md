Releases 0.19.0, 0.19.1, and 0.19.2 happened in quick succession so see also
* [[ReleaseNotes0190]]
* [[ReleaseNotes0192]]

# Release 0.19.1

* release data 11/05/18
* [release announcement](https://www.mdanalysis.org/blog/)
* [CHANGELOG](https://github.com/MDAnalysis/mdanalysis/blob/release-0.19.1/package/CHANGELOG)

## CHANGELOG
### Fixes
   * limit output of `ChainReader.__repr__` (#2109)
   * added missing docs for lib.pkdtree (#2104)
   * Added sphinx markup for FrameIterator (#2106)
   * fixed error for residues and segments containing 0 atoms (#1999)
   * fixed numpy deprecation warnings (#2122, #2123)
   * Fixed reading PDB files with DOS line ending (#2128)

### Deprecations
   * Default ``filename`` directory of `align.AlignTraj` is deprecated and will change in 1.0 to the current directory.

## Authors
orbeckst, PicoCentauri, richardjgowers, zemanj