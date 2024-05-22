Each beamline should have it's own file in the `beamlines` folder, in which the particular devices for the beamline are instantiated. The file should be named after the colloquial name for the beamline. For example:
* `i03.py`
* `i04_1.py`
* `vmxi.py`

## System Tests

Once you have made a beamline file you should make a system test for it in `tests/system_tests`. This test should connect to all the devices on your beamline and confirm they connect, therefore you know your PVs are correct. This can be run on any machine with read access to the PVs (so a developer machine is fine) but it cannot currently be run in the CI. You can run these tests using `python tests/system_tests/test_i03_system.py`

## Beamline Modules

Beamline modules (in `dodal.beamlines`) are code-as-configuration. They define the set of devices and common device settings needed for a particular beamline or group of similar beamlines (e.g. a beamline and its digital twin). Some of our tooling depends on the convention of _only_ beamline modules going in this package. Common utilities should go somewhere else e.g. `dodal.utils` or `dodal.beamlines.common`.