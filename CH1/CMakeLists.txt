cmake_minimum_required( VERSION 2.8 )
project( HelloSLAM )
add_library( hello_shared SHARED libHelloSLAM.cpp )
add_executable( helloSLAM helloSLAM.cpp )
