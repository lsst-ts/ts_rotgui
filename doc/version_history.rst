.. py:currentmodule:: lsst.ts.rotgui

.. _lsst.ts.rotgui-version_history:

##################
Version History
##################

.. towncrier release notes start

.. _lsst.ts.rotgui-0.5.5:

-------------
0.5.5
-------------

* Fix the unit tests from the ``qasync`` 0.29.0a1 version and remove the workaround.

.. _lsst.ts.rotgui-0.5.4:

-------------
0.5.4
-------------

* Add the ``local_scheme="no-local-version"`` to the **setup.py**.

.. _lsst.ts.rotgui-0.5.3:

-------------
0.5.3
-------------

- Workaround the issue of the Qt and asyncio event loops in Python 3.14.

.. _lsst.ts.rotgui-0.5.2:

-------------
0.5.2
-------------

- Add and update the license header.

.. _lsst.ts.rotgui-0.5.1:

-------------
0.5.1
-------------

- Fix the ruff format.
- Update the **documenteer.toml**.

.. _lsst.ts.rotgui-0.5.0:

-------------
0.5.0
-------------

* Add the dependencis of **ts_utils** and **ts_simactuators**.
* Add the ``tab_target.py``.
* Support the tracking of targets.
* Update the UML diagrams.
* Add the ``documenteer.toml``.
* Update the ``Jenkinsfile.conda`` to remove the ``use_pyside6`` option, which is the default value.

.. _lsst.ts.rotgui-0.4.6:

-------------
0.4.6
-------------

* Adapt the qasync v0.28.0.
* Reformat by ruff.

.. _lsst.ts.rotgui-0.4.5:

-------------
0.4.5
-------------

* Update the **ts-conda-build**.
* Improve the ``test_application.py``.
* Assign the qasync version in ``meta.yaml``.

.. _lsst.ts.rotgui-0.4.4:

-------------
0.4.4
-------------

* Simplify the ``setup.py``.

.. _lsst.ts.rotgui-0.4.3:

-------------
0.4.3
-------------

* Add the **QT_QPA_PLATFORM** to ``meta.yaml`` to fix the test section of conda recipe.

.. _lsst.ts.rotgui-0.4.2:

-------------
0.4.2
-------------

* Improve the ``setup.py`` to support the version of Python 3.11 and 3.12.

.. _lsst.ts.rotgui-0.4.1:

-------------
0.4.1
-------------

* Add the user guide and error handling documents.

.. _lsst.ts.rotgui-0.4.0:

-------------
0.4.0
-------------

* Depend on the **ts_hexrotcomm**.
* Copy the **structs.py** from the **ts_mtrotator**.
* Add the ``MAX_ACCELERATION`` and ``MAX_JERK`` to **contants.py**.
* Update the enum value to be consistent with the **ts_rotator_controller**.
* Remove the **config.py**.
* Fix the input pin in **TabDriveStatus**.
* Support the TCP/IP communication with the controller.
* Update the **MainWindow** to connect/disconnect the controller.
* Extract the **TabConfig** from **TabTelemetry**.
* Update the **TabTelemetry** to show the current data.
* Remove the log button in **ControlPanel**.
* Support the simulation mode.

.. _lsst.ts.rotgui-0.3.2:

-------------
0.3.2
-------------

* Remove the **ts_idl**.

.. _lsst.ts.rotgui-0.3.1:

-------------
0.3.1
-------------

* Fix the **Jenkinsfile.conda**.
* Use the **NUM_STRUT** in the **Model** class.
* Fix the format.
* Update the **class_rotgui.mmd**.

.. _lsst.ts.rotgui-0.3.0:

-------------
0.3.0
-------------

* Rename ``run_application()`` to ``run_gui()``.
* Read the configuration file in **ts_config_mttcs**.
* Add the **signals.py**, **config.py**, and **status.py**.

.. _lsst.ts.rotgui-0.2.0:

-------------
0.2.0
-------------

* Implement the telemetry and power widgets.
* Add the new commands to control panel.
* Move the functions from the drive status and control panel widgets to **ts_guitool**.

.. _lsst.ts.rotgui-0.1.0:

-------------
0.1.0
-------------

* Initial framework.
