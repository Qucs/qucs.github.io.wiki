Initially, qucs was a Qt3 application. Qt4 introduced big API changes -> porting by means qt3to4 tool  [http://qt-project.org/doc/qt-4.8/qt3to4.html] and manual work; e.g. [http://qt-project.org/doc/qt-4.8/porting4.html].

Leftovers are Q3VBoxLayouts which need to be ported manually (typically, a QWidget with a QVBoxLayout is created instead), and some other classes from the Qt3Support module.

The porting can be done in a very localized manner (typically, replace classes and adapt some methods calls) - no "big" changes across several modules / files have to be made!