# CMakeLists.txt has to be located in the project folder and cmake has to be
# executed from 'project/build' with 'cmake ../'.

cmake_minimum_required(VERSION 3.10)
project(service_discovery VERSION 1.0 DESCRIPTION "Service discovery based on AVAHI")
find_package(Rock)

rock_init()
rock_standard_layout()
