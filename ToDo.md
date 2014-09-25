# ToDo

## Ordered List

1. (done) Implement getting tmp-dir for ipc-port in c++ (simple_sensor), most probably using std::getenv()
 - (open) And write a proper test for it!
1. Refine build process
 1. Switch build tool chain from make to cmake
 1. Use cmake to deploy 
   - still needs to be decided if proper deployment makes sense at this point, but simple copying of executables and dependencies to a dedicated directory should be done at least
 1. intercooporate python and c++ building
   - either use cmake to build/deploy python, or the other way around
1. Use proper way to parse command line arguments, especially in python
 - c++ can be neglected for the moment, as it's likely that all c++ will be started from python at some point
1. Evaluate if cython can do all calculation heavy stuff that needs to be done
 - the driver part, i.e. the part that provides 'raw' data, will most likely stay in c++, but mostly for practice
1. Move simulation implementation to a standalone (C++-)library
 1. This depends on getting compiling working with linking
 1. Also needs decision on how to handle the process of compiling, copying and then using libs
  - Problem here: where are differences for temporary builds and final install, this should be covered by general programming style-guides/conventions

## Unordered List

- convert v0.1 documentation from markdown to Latex?
- use virtualenv for python
- use a virtual machine to test deployment and execution
 - this should integrate with using buildbots for building and then automatically deploy to a virtual machine
- Add command line arguments to switch between constant value and random values for the simple simulator
 - removed from the ordered list, as it's not really important
- Check up on ./configure, make, make install
 - Look at e.g. the corresponding zeromq files
- evaluate data-management solutions 
 - i.e. possibilities to store/access/find data sets of generated or recorded offline data to either post-process or refeed into the system
- elaborate means to access the offline data in a way similar to real/online measurements
 - In the end, that just means to write a tool that reads offline data and provides them with the same mechanisms that the online simulator and the hardware driver use
 - Eventually, access to data could be possibly be either timing dependent (time goes by even when not polling the data), or independent, for debugging 
- graphical data visualization (using the same way of access as the rudimentary visualization) 
 - offline and online visualization! 
- look more into 'imusim' and see if that can be used or if there are critical limitations 
- generate appropriate data to simulate movements of a 6DOF imu as follows: 
 - exact data for positions with high sampling rate 
 - blurred (gauss?) version of the above, eventually as on-the-fly option 
 - Note: generate at least some movements as a close-loop, to be able to run them indefinitely
 - Note: the invensense MPU6050 integrates 'motion fusion', so the final orientation is directly available. Raw data of the accelerometers may still be needed.
- Improve logo
 - Also, derive icon from logo 
- a nice addon would be to have the possibility to have an interactive visualization of the current IMU position which allows to move the imu virtually through mouse/keybord (or other) input. This could be useful to have a more immersive way to test the effects of imu input
 - Care for the imu driver triggering actions on this kind of interactive simulator! IMUCeption!!!
- Check up on progress in available sensors, especially on pose estimation with RFID
- Checkout “atom” text editor
- setup buildbot (or similar) for deployment, testing, and so on
- look into using trac or github for issues
- look into some more android apps that work with the programs used for development
- doxygen or alternatives (reStructuredText/Sphinx?) for documentation
- switch (github) wiki to reStructuredText
- Evaluate the 'high level' c++ interface for zeromq
- Develop a way to make parametrization for finger-pose detection/interpretation
 - e.g. how many different sections, how wide, how deep etc
 - Parametric surface description?
- Eventually change build mechanics from make to e.g. cmake or waf
 - qmake and autotools are not really considered
 - Also look into 'Dart' from KitWare
- See into how to manage dependencies depending (…) on the target platform/OS
 - e.g. dlls for windows, so for linux
- Support for mobile devices?
 - Android (priority)
 - Raspberry Pi (already working for raspbian?)
 - iOS (who does really care)
- Keep track of the development of Khronos Groups StreamInput
- (sensor-) data interpolation
 - Sensors with equidistant sampling rate vs. (somewhat) unpredictable measurement-timestamps

## Done

1. setup git as version control system
 setup bugs everywhere as distributed issue manager 
1. First pass of logo as svg
1. Basic sensor simulator is working, sending a stream of fixed values over ipc (zmq)
 1. Provides a stream of double values as a localhost ipc and tcp based (zmq-)publisher
1. Implement a very simple sensor data simulator, i.e. one that constantly delivers/reports the same static values
 - First implementation will use a simple sensor that provides a single channel of raw double values
   - Value will be constant at first
 - This functionality will be time critical later, so use C++ here
 - This top incorporates some of the following steps, i.e. build mechanisms, threading and communication
1. Get the build mechanisms running for the simple data simulator
 1. Create Makefile
 1. Get Debugging to work
 1. Find out how to properly link to dependencies (in linux only at first)
1. Implement threading using C++11  threading
 - This is primarily for sensor polling (which is used for the simulated sensor)
 - Will also come into effect for the receiving side of a connection, especially for intra-process communication with callbacks
1. Implement rudimentary access to the basic sensor data simulator
 - Using IPC (hopefully 1-to-n communication is not hard to do)
 - This should consider to be easily swappable to a real sensor(-system) (which is basically a given with IPC)
1. Implement very simple (console?) output for the sensor data
 - Note: That there is in fact a simulator providing the data should not matter at this point, i.e. this simple visualization should connect to some IPC, which both simulator and real sensor-driver will use. Which one to connect to should be configurable.
 - Use python for this
1. Use googles protobuf or similar for data sending
 - Important when exchanging data between different languages
 - Not really important in regards to exchanging data between different machines, as currently only localhost communication is considered
1. Checkout 'gollum', as git based wiki, and its ability to be used distributively
 - Alternatively, use gitit as git-based wiki (and probably migrate this file and others)
    - Not needed, gollum works fine for now!
1. use github to push the git repo to 
1. write up a very basic documentation on how the current version of programs work, i.e. how to:
 - build
 - configure, start, control and stop the 'simple_sensor' data server/provider
 - configure, start, control and stop the python 'receiver' and 'receiver_kivy' as well as the c++ based 'simple_receiver'
 - note somewhere, that 'receiver_pygame' is deprecated
1. Make the current version a proper 'version'
 - tagged as 'v0.1'
1. Decided to apply the branching-scheme from that one [webpage](http://nvie.com/posts/a-successful-git-branching-model/) ... in short:
 1. Commits to Master are always new versions
 2. Use one side branch to develop the next version
 3. Use separate side branches to develop major new features