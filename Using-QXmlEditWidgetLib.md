# Using the QXmlEditWidget lib in your app

## Introduction

Here is the how to use/integrate some QXmlEditWidgets in your own application 

## Details

* download the source package of your choice from version 0.7 (0.6 and lower were not using libraries)
* compile the src/QXmlEditWidget.pro with QtCreator or qmake command line 
* find in the build dir the files libQXmlEditWidget0.a, QXmlEditWidget0.dll, QXmlEditWidget.so,...
* in your app .pro file : add path to the QXmlEdit include dir : INCLUDEPATH += .../qxmledit/src
* in your app .pro file : add path to the QXmlEdit build dir : LIBS += -L.../build
* in your app .pro : add LIBS += -lQXmlEditWidget
* check that you can still build your app
* in your code, where you want to insert a QXmlEditWidget :

```c++
      include "xmleditwidget.h"
      ...
       XmlEditWidget* e = new XmlEditWidget(this);
          QFile f("../.../my.xml");
          f.open(QIODevice::ReadOnly);
          QTextStream ts(&f);
          QString xml = ts.readAll();
          bool ischange = true, isask = true;
          e->loadText(xml, ischange, isask);
```

Don't forget to insert this widget in any of your layout.