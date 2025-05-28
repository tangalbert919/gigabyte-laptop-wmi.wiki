# 0.1.0

* Support silent mode on old Aero models
* Support added for custom fan curves
* Fix reporting temps in hwmon
* Support added for reading battery cycles
* Implement GPU boost
* Fix probing charging mode
* Miscellaneous fixes for DKMS support
* Handle fans controlled separately (seen on AORUS 15 BKG, other AORUS models have this too)
* Move to `aorus_laptop` in sysfs
* Add USB toggles (currently useless)

# 0.0.3
* Rename kernel driver to aorus-laptop
* Add support for old Aero models
* Improve fan mode logic
* Drop using WMI strings for calling WMI methods
* Implement reading motherboard temperature

# 0.0.2
* Save raw value for custom fan speed
* Detect auto-maximum mode during probe

# 0.0.1
* Initial release