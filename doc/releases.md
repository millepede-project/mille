\page release_page List of stable releases
 
## Version history

### Version V01-01-05

CMake improvements for portability 

### Version V01-01-04

Add `.mille` as a supported file extension for C-binaries. 

### Version V01-01-03

Fix to race condition in `readMilleC`, dedicated unit test

### Version V01-01-02

Further fixes to thread-safety in MilleRecordLocalBuffer, dedicated MT unit test

### Version V01-01-01

Fix to MilleRecordLocalBuffer, update to unit tests
* do not use in multi-threaded running - superseded by 01-01-02 * 

### Version V01-01-00

Add MilleRecordLocalBuffer class to support thread-local Mille accumulation in multi-threaded environments
* do not use, use V01-01-02 or later instead *

### Version V01-00-05

Fix clang-warnings

### Version V01-00-04

Update CMakeLists - do not touch `CMAKE_CXX_COMPILER` 

### Version V01-00-03 (new)

Change install location for MilleF fortran module - supports latest (V05-01-02 and later) MP-II versions

### Version V01-00-02

Clean up ROOT dependency - safe build / tests without ROOT, no enforced ROOT C++ standard 

### Version V01-00-01

Fix a missing header in a unit test 

### Version V01-00-00 

First "stable" release version 

### Version V00-01-02

Skip zero derivatives also for local derivative block

### Version V00-01-01

Add float interface to MilleRecord::addData

### Version V00-01-00 

Initial release
