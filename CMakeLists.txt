# CMakeLists.txt
cmake_minimum_required(VERSION 3.10)
project(lightd)

# Set output directories for binaries and libraries
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Find required packages
find_package(OpenSSL REQUIRED)

# Include directories
include_directories(include ${OPENSSL_INCLUDE_DIR})

# Add the executable
add_executable(lightd 
    src/server.c 
)

# Link with required libraries
target_link_libraries(lightd ${OPENSSL_LIBRARIES} pthread)
