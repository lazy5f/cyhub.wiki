## Mac

### How to build SimpleITK for python3.x on Mac

1. Install PCRE(Perl Compatible Regular Expressions)
  * ```$ brew install pcre```

1. Install Swig
  * download swig : http://www.swig.org/download.html
  * ```$ cd [swig path]```
  * ```$ ./configure```
  * ```$ make```
  * ```$ sudo make install```

1. Download SimpleITK source
  * http://www.simpleitk.org/SimpleITK/resources/software.html

1. Open 'SimpleITK_x_x_x/SuperBuild' using CMake

1. Set configurations relate to Python and Swig
  * e.g) Python/Swig version, path and so on

1. Configure and Generate

1. Execute 'make'
  * ```$ make```