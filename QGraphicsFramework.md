Current implemetation seems to be rather low-level drawing routines with rather complicated architecture. Some classes used will not be support by Qt5 anymore => long-term issue to make the code future-proof.

The idea is to use the QGraphicsFramework [http://qt-project.org/doc/qt-4.8/graphicsview.html] for drawing schematics. It is a high performance framework, allowing for a higher level of abstraction.

The proposal is to make all components subclasses of QGraphicsItem and the schematic becomes a QGraphicsScene / QGraphicsView. Wires will be subclasses of QGraphicsItem class as well.


### Status

* There is a proof of concept here https://github.com/ClemensFMN/QucsQT5PoC which allows placement of components, connecting them via wires, and exporting the schematic as a netlist. Component attributes (e.g. resistance...) is not implemented; this should be no big issue. What is complicated, though, is the drawing of wires on a grid in a rectangular fashion. It is also unclear how to integrate this standalone approach back into qucs.

* There is one branch "new_GraphicsView" on sourceforge git, one at Github  [https://github.com/guitorri/qucs/tree/GraphicsView] which are based on the current qucs source. Components subclass QGraphicsItem, but currently no wries are supported.

* In the move we should attempt to clearly separate the logic from the graphics and UI. That would make easier if we decide to change again the graphics in the future.

### Alternatives

* Another option is to redesign the graphics around the recent Qt QML. QML [[wiki](http://en.wikipedia.org/wiki/QML)] [[Qt](http://qt-project.org/doc/qt-5.0/qtqml/qtqml-index.html)] is a javascript-base declarative language for designing UI interfaces. It is meant to make use of OpenGL and used in touch based devices. Supposedly it performs better than QGraphicsFramework (which is said not to receive any further performance improvements). This move would mean that the Qucs GUI logic and graphics need to be clearly separated, which is not a bad thing, perhaps very laborious task.

* Counter argument against QML. QGraphicsFramework is good enough to very good. Learning QML at this moment is not the best for the project. To exemplify, other applications [[KLayout](http://www.klayout.de/)] can draw an immense amount of things effectively with this framework. 