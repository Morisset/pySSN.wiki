# Introduction
At some point it starts to become inescapable to switch from python 2 to 3 (that's not a big issue, except the management of strings, bytes and unicode...) and to also switch from Qt4 to Qt5 (that's seems to be a really bigger issue)!

# Python 2 to 3
* Transform all the unicode() into str()
* Transform basestring to str in some isinstance
* create and use a execfile routine

# Qt4 to Qt5
* Transform all the Qt4 into Qt5 in the different parts of the code.
* transform all the QtGui.XXX into QtWidgets.XXX