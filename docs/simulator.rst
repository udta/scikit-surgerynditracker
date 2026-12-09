Offline simulator
=================

The optional ``ndicapi-sim`` package provides synthetic tracking data
through the existing ``NDITracker`` interface. The package generates the
data; the tracker handles configuration, pose conversion and smoothing.

Installation
------------

Install the tracker with simulator support::

    python -m pip install "scikit-surgerynditracker[simulator]"

For an existing tracker installation, install the simulator from PyPI::

    python -m pip install ndicapi-sim

Usage
-----

Select ``simulator`` as the tracker type::

    from sksurgerynditracker.nditracker import NDITracker

    tracker = NDITracker({
        "tracker type": "simulator",
        "romfiles": ["pointer.rom", "reference.rom"],
        "simulation": {"visibility interval": 0},
    })
    try:
        tracker.start_tracking()
        handles, timestamps, frames, poses, quality = tracker.get_frame()
    finally:
        tracker.close()

ROM paths serve as tool descriptions; the files need not exist.
Existing tracker configurations can be reused by changing
``"tracker type"`` to ``"simulator"``.

The ``romfiles`` entries determine the tool count and descriptions unless
``simulation["tool count"]`` overrides the count. Without ``romfiles``,
the simulator creates two tools. Serial ports and network addresses in
an existing configuration are ignored in simulator mode.

Options are passed through the ``simulation`` dictionary. The example
disables visibility changes; by default, tools alternate between visible
and missing every four seconds. Quaternion output and smoothing use the
normal tracker settings. The existing ``dummy`` behaviour is unchanged.

Missing transforms and quality values are returned as NaN by the tracker.
Smoothing may retain earlier visible samples; use ``"smoothing buffer": 1``
when observing visibility changes directly.

See the `simulator documentation`_ for configuration options and
generated-data behaviour.

Development
-----------

From the tracker repository, install the optional simulator dependency::

    python -m pip install ".[simulator]"

Then run the tracker integration tests::

    python -m pytest -q tests/test_sksurgerynditracker_simulator.py
    python -m pytest -q tests/test_simulator_optional.py

The main CI workflow tests the base installation first, then installs the
optional simulator and runs the integration tests. Both stages contribute
to the tracker coverage report.

.. _`simulator documentation`: https://pypi.org/project/ndicapi-sim/
