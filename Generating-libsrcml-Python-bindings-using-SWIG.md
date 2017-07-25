* Install swig. For MacOS:

  ```bash
  % brew install swig
  ...
  % swig -version
  ```

* Going to have to create some files. These files can be found in a [gist](https://gist.github.com/mlcollard/7c80db54ff8c59469640318c5cdd1ae4)

  Makefile:

  ```make
  all:
	swig -Wall -python srcml.i
	gcc -fPIC -Wall -Wextra -shared srcml_wrap.c -o _srcml.so -L/usr/local/lib/ -lsrcml -I/usr/include/python2.7/ -lpython2.7

  clean:
	rm -f srcml_wrap.c _srcml.so srcml.py srcml_wrap.c
  ```

  srcml.i

  ```txt
  %module srcml

  %{
  #include "srcml.h"
  %}

  %include "srcml.h"
  ```

  Also going to have to get the srcml.h that you want, e.g.,

  ```bash
  cp ~/srcML/src/libsrcml/srcml.h .
  ```
  So at this point you have the following files:
  ```bash
  $ ls -1
  Makefile
  srcml.h
  srcml.i
  ```

* Now run make

  ```bash
  $ make
  swig -Wall -python srcml.i
  gcc -fPIC -Wall -Wextra -shared srcml_wrap.c -o _srcml.so -L/usr/local/lib/ -lsrcml -I/usr/include/python2.7/ -lpython2.7
  ```

  and you should now have the following files:

  ```bash
  $ ls -1
  Makefile
  _srcml.so
  srcml.h
  srcml.i
  srcml.py
  srcml_wrap.c
  ```
* Now you can use the libsrcml functions from python

  ```bash
  % python
  >>> import srcml
  >>> srcml.srcml_version_number()
  9005
  >>> srcml.srcml("srcml.h", "srcml.h.xml")
  0
  >>> srcml.srcml("srcml.h.xml", "srcml2.h")
  0
  ```
  If you look on your directory, you should see `srcML.h.xml`, and `srcml2.h`, which is identical to `srcML.h`