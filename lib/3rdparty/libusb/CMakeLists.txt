cmake_minimum_required(VERSION 3.11)

add_library(libusb SHARED IMPORTED GLOBAL)

set_property(TARGET libusb PROPERTY INTERFACE_INCLUDE_DIRECTORIES ${CMAKE_CURRENT_LIST_DIR}/include)

if(WIN32)
    if(CMAKE_GENERATOR STREQUAL "Visual Studio 16 2019" )
        # vs 2019 x64
        set_target_properties(libusb PROPERTIES
            IMPORTED_LOCATION "${CMAKE_CURRENT_LIST_DIR}/lib/win/x64/libusb-1.0.dll"
            IMPORTED_IMPLIB "${CMAKE_CURRENT_LIST_DIR}/lib/win/x64/libusb-1.0.lib"
            )
    else()
        # vs 2017 x86
        set_target_properties(libusb PROPERTIES
            IMPORTED_LOCATION "${CMAKE_CURRENT_LIST_DIR}/lib/win/libusb-1.0.dll"
            IMPORTED_IMPLIB "${CMAKE_CURRENT_LIST_DIR}/lib/win/libusb-1.0.lib"
            )
    endif()
endif()

if(APPLE)
    find_library(LIBUSB_SYSTEM_LIBRARY
        NAMES usb-1.0 libusb-1.0
        PATHS /opt/homebrew/lib /usr/local/lib
    )

    if(LIBUSB_SYSTEM_LIBRARY)
        set_property(TARGET libusb PROPERTY IMPORTED_LOCATION ${LIBUSB_SYSTEM_LIBRARY})
    else()
        set_property(TARGET libusb PROPERTY IMPORTED_LOCATION ${CMAKE_CURRENT_LIST_DIR}/lib/mac/libusb-1.0.0.dylib)
    endif()
endif()

if("${CMAKE_CXX_COMPILER_ID}" STREQUAL "GNU")
    set_property(TARGET libusb PROPERTY IMPORTED_LOCATION ${CMAKE_CURRENT_LIST_DIR}/lib/linux/libusb-1.0.so)
endif()

if(ANDROID)
    set_property(TARGET libusb PROPERTY IMPORTED_LOCATION ${CMAKE_CURRENT_LIST_DIR}/lib/android/${ANDROID_ABI}/libusb1.0.so)
endif()
