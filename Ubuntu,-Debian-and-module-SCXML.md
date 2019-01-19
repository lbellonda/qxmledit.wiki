The SCXML module is part of Qt5 starting from Qt5.7, however in some distributions, mainly Debian and derivatives like Ubuntu, it is not present in the base system.

It is possible to compile QxmlEdit excluding the SCXML module using an option to qmake, QXMLEDIT_DISABLE_SCXML, or its equivalent environment variable as described in the INSTALL file, using the "devel" branch.