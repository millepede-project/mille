\page changelog_page Recent Changes

# Full list of recent changes

Changes are presented in reverse chronological order.

2026-12-09: 
- Update cmake config to remove need for patching in LCG 

2026-11-13: 
- Add `.mille` to the list of file extensions auto-resolved as C-binary. 

2026-11-09: 
- Fix to race condition in readMilleC
- Add dedicated MT reading unit test

2026-10-05: 
- Additional fix to MilleRecordLocalBuffer
- Add dedicated MT writing unit test

2026-08-26: 
- Bugfix to MilleRecordLocalBuffer
- Update unit tests to cover additional failure scenarios

2026-08-18: 
- Add MilleRecordLocalBuffer to support Mille use in multi-threaded environments

2026-06-08: 
- Remove manual compiler lookup from CMakeLists
- Fix clang warnings

2026-05-26: 
- Change install location for MilleF module file 

2026-03-19: 
- Clean up ROOT configuration in CMakeLists
- Fix missing include in unit test

2026-01-26: 
- Fix import in python example script

2026-01-23: 
- Enable skipping of zero derivatives also for the local parameters

2026-01-22: 
- Improve doc, add float signature to MilleRecord::addData

2026-01-21: 
- Initial release 
