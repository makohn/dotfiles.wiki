`brew install swig`

Official Homepage: [http://www.swig.org/](http://www.swig.org/)

Tutorials: [http://www.swig.org/tutorial.html](http://www.swig.org/tutorial.html)

Generating libraries with g++: [https://renenyffenegger.ch/notes/development/languages/C-C-plus-plus/GCC/create-libraries/index](https://renenyffenegger.ch/notes/development/languages/C-C-plus-plus/GCC/create-libraries/index)

SWIG Java: [http://www.swig.org/Doc1.3/Java.html](http://www.swig.org/Doc1.3/Java.html)

SWIG Java-C-Pointer handling: [http://web.mit.edu/svn/src/swig-1.3.25/Examples/java/pointer/index.html](http://web.mit.edu/svn/src/swig-1.3.25/Examples/java/pointer/index.html)


---
## DeepSpeech

### Generating JNI classes and C++ wrapper:

`swig -c++ -java deepspeech.i`


### Building object files
`g++ -c deepspeech_wrap.cxx -I/System/Library/Frameworks/JavaVM.framework/Versions/Current/Headers -I..`

(-I.. since `deepspeech.h` is in parent dir)

### Linking with libdeepspeech.so shared library:
`g++ -shared -L/usr/local/lib/ -ldeepspeech deepspeech_wrap.o -o ds.so`

(If libdeepspeech.so is in /usr/local/lib)

---
## JNI:

Cookbook:
[http://jnicookbook.owsiak.org/recipe-No-001/](http://jnicookbook.owsiak.org/recipe-No-001/)

How to load library (troublesolving):
[https://www.chilkatsoft.com/java-loadLibrary-Linux.asp](https://www.chilkatsoft.com/java-loadLibrary-Linux.asp)

