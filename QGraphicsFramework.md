Current implemetation seems to be rather low-level drawing routines with rather complicated architecture. Some classes used will not be support by Qt5 anymore => long-term issue to make the code future-proof.

The idea is to use the QGraphicsFramework [http://qt-project.org/doc/qt-4.8/graphicsview.html] for drawing schematics. It is a high performance framework, allowing for a higher level of abstraction.

The proposal is to make all components subclasses of QGraphicsItem and the schematic becomes a QGraphicsScene / QGraphicsView. Wires will be subclasses of QGraphicsItem class as well.


### Status

* There is a proof of concept here https://github.com/ClemensFMN/QucsQT5PoC which allows placement of components, connecting them via wires, and exporting the schematic as a netlist. Component attributes (e.g. resistance...) is not implemented; this should be no big issue. What is complicated, though, is the drawing of wires on a grid in a rectangular fashion. It is also unclear how to integrate this standalone approach back into qucs.

* There is one branch "new_GraphicsView" on sourceforge git, one at Github  [https://github.com/guitorri/qucs/tree/GraphicsView] which are based on the current qucs source. Components subclass QGraphicsItem, but currently no wries are supported.