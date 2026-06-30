# Copyright 2023-2024 DreamWorks Animation LLC
# SPDX-License-Identifier: Apache-2.0

# TODO: setting this/these should not be necessary before calling find_package.
# see: https://stackoverflow.com/questions/55217771/boostcmake-no-suitable-build-variant
set(BUILD_SHARED_LIBS ON)
find_package(Boost REQUIRED)
add_compile_definitions(BOOST_NO_CXX98_FUNCTION_BASE)

# the DWA installation of pxrConfig.cmake lives in
# the usd_imaging Rez package. To work correctly, it
# requires env vars REZ_USD_CORE_ROOT, REZ_USD_IMAGING_ROOT
# and PXR_INCLUDE_DIRS to be set (e.g. in CMake preset).
# A standard installation should not require these...
if(NOT pxr_FOUND)
    find_package(pxr REQUIRED)
endif()

find_package(Python REQUIRED COMPONENTS Development)

set(MOONRAY_SDR_PXR_PYTHON_LIB "")
set(_moonraySdrPxrLibPrefixes "")
if (DEFINED PXR_LIB_PREFIX)
    list(APPEND _moonraySdrPxrLibPrefixes "${PXR_LIB_PREFIX}")
endif()
if (DEFINED ENV{PXR_LIB_PREFIX})
    list(APPEND _moonraySdrPxrLibPrefixes "$ENV{PXR_LIB_PREFIX}")
endif()
foreach(_pxrLibPrefix IN LISTS _moonraySdrPxrLibPrefixes)
    if (NOT MOONRAY_SDR_PXR_PYTHON_LIB AND
        EXISTS "${_pxrLibPrefix}/libpxr_python.dylib")
        set(MOONRAY_SDR_PXR_PYTHON_LIB
            "${_pxrLibPrefix}/libpxr_python.dylib")
    endif()
endforeach()
if (MOONRAY_SDR_PXR_PYTHON_LIB)
    message(STATUS "MoonRay SDR: using PXR Python library: ${MOONRAY_SDR_PXR_PYTHON_LIB}")
    add_library(MoonRaySdrPxrPython SHARED IMPORTED GLOBAL)
    set_target_properties(MoonRaySdrPxrPython PROPERTIES
        IMPORTED_LOCATION "${MOONRAY_SDR_PXR_PYTHON_LIB}")
endif()

add_subdirectory(moonrayShaderDiscovery)
add_subdirectory(moonrayShaderParser)

install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/sitecustomize.py
        DESTINATION lib/python
)
