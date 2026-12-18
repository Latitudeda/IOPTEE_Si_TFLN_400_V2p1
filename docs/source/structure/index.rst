PDK structure
======================

Process Design Kit (PDK) is a tool for designated users to generate circuit layouts based on IOPTEE design rules and technology settings.

``IOPTEE_Si_TFLN_400_V2p1_Latitudeda`` package includes five subfolders: ``components``, ``examples``, ``schematic``, ``symbols``, and ``technology``.

* ``components``

    * Fixed cells: All fixed cells, including ``Edge Coupler``, ``Grating Coupler`` and ``MultiMode Interferometer``, are named and designed by **IOPTEE** and cannot be changed.

    * Parametrized cells (PCells): Designed by **IOPTEE**, including ``Mach-Zehnder modulator``, ``Heater`` and ``Microring`` and by **LDA**, including ``Bend``, ``Straight``, ``Bondpad``, etc. Please see ``gpdk > components`` for more designed components by **LDA**.

* ``examples``

    * ``link.py`` : Test circuit to test if the cell, auto routing, and auto link function works normally under the PDK setting. Please see ``gpdk > examples`` for more circuit examples.

* ``schematic``

    * Store the schematic setting for linking PhotoCAD to AdvancedSDL.

* ``symbols``

    * Store the symbol setting for linking PhotoCAD to AdvancedSDL.

* ``technology``

    * Store the technology setting which matched the IOPTEE design rules. We recommend users not to change the settings in technology folder.

    * See chapter ``Technology setting`` for more specific definition.

* ``IOPTEE_Si_TFLN_400_V2p1_Latitudeda.lyp`` : This file allows layout tools e.g. KLayout to recognize the layer information when displaying gds file to the layout tool.

    .. image:: ../images/lyp.png

