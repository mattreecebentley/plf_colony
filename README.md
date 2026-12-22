# plf::colony
A simple header-only unordered data container providing fast iteration/insertion/erasure while maintaining pointer/iterator/reference validity to non-erased elements.
Only plf_colony.h, plf_tools.h and plf_tools_undef.h are required to use this in your own projects. Just #include plf_colony.h, that's all.

Documentation and function descriptions here: https://plflib.org/colony.htm#functions

 - A conan package for colony is available here: https://conan.io/center/plf_colony
 - A build2 package for colony is available here: https://cppget.org/plf-colony
 - Natvis support for MSVC has been added.
 - The cmake stuff in the repo is just for the upload-checking CI, you don't need it.

plf::colony is C++98/03/11/14/17/20/23/26-compatible.


![Infographic describing the container](https://i.imgur.com/tnRmFBv.png)
