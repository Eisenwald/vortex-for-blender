<!--
Keep this document short & concise,
linking to external resources instead of including content in-line.
See 'release/text/readme.html' for the end user read-me.
-->

Vortex for Blender
==================

**Vortex for Blender** is an experimental, performance-oriented fork of Blender focused on achieving real-time, high-FPS viewport playback, low-latency physics simulation, and streamlined rendering pipelines.

### Core Objectives
- **Real-Time Viewport & Playback:** Reducing evaluation overhead in Blender's Dependency Graph (`Depsgraph`) to sustain high, stable frame rates on complex animated scenes.
- **Low-Latency Physics & Animation:** Optimizing multi-threaded execution and memory copy paths between skeletal deformation, physics solvers, and GPU draw buffers.
- **Modular Isolation:** Keeping custom real-time execution modules decoupled (`source/blender/vortex/`) to maintain clean upstream synchronization with official Blender releases.

### Roadmap (Phase 1)
- [ ] Baseline viewport & physics frame-time profiling (`ms` / `FPS` benchmarks)
- [ ] Isolated `vortex` core module integration in C/C++
- [ ] Low-overhead state caching for real-time playback loops
- [ ] Automated benchmark suite for reproducible performance validation

---

> [!IMPORTANT]
> Cloning from this [GitHub mirror](https://github.com/blender/blender) may cause Git LFS errors. To avoid this, use `GIT_LFS_SKIP_SMUDGE=1` when doing your initial clone.  
> See [the documentation](https://developer.blender.org/docs/handbook/contributing/using_git/clone_update/#github-mirror) for full instructions.

Upstream Blender
================

Blender is the free and open source 3D creation suite.
It supports the entirety of the 3D pipeline—modeling, rigging, animation, simulation, rendering, compositing,
motion tracking and video editing.

Project Pages
-------------

- [Main Website](http://www.blender.org)
- [Reference Manual](https://docs.blender.org/manual/en/latest/index.html)
- [User Community](https://www.blender.org/community/)

Development
-----------

- [Build Instructions](https://developer.blender.org/docs/handbook/building_blender/)
- [Code Review & Bug Tracker](https://projects.blender.org)
- [Developer Forum](https://devtalk.blender.org)
- [Developer Documentation](https://developer.blender.org/docs/)

License
-------

Blender and this fork are licensed under the GNU General Public License, Version 3.
Individual files may have a different but compatible license.

See [blender.org/about/license](https://www.blender.org/about/license) for details.
