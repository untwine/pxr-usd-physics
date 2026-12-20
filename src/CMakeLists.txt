configure_file(
    pxr/usdPhysics/pxr.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdPhysics/pxr.h
    @ONLY
)

add_library(usdPhysics
    pxr/usdPhysics/articulationRootAPI.cpp
    pxr/usdPhysics/collisionAPI.cpp
    pxr/usdPhysics/collisionGroup.cpp
    pxr/usdPhysics/distanceJoint.cpp
    pxr/usdPhysics/driveAPI.cpp
    pxr/usdPhysics/filteredPairsAPI.cpp
    pxr/usdPhysics/fixedJoint.cpp
    pxr/usdPhysics/joint.cpp
    pxr/usdPhysics/limitAPI.cpp
    pxr/usdPhysics/massAPI.cpp
    pxr/usdPhysics/materialAPI.cpp
    pxr/usdPhysics/meshCollisionAPI.cpp
    pxr/usdPhysics/metrics.cpp
    pxr/usdPhysics/parseUtils.cpp
    pxr/usdPhysics/prismaticJoint.cpp
    pxr/usdPhysics/revoluteJoint.cpp
    pxr/usdPhysics/rigidBodyAPI.cpp
    pxr/usdPhysics/scene.cpp
    pxr/usdPhysics/sphericalJoint.cpp
    pxr/usdPhysics/tokens.cpp
)

target_include_directories(usdPhysics
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

# Compile features can only raise the effective standard, so this can't be
# undercut by a toolchain file that pre-sets CMAKE_CXX_STANDARD lower.
target_compile_features(usdPhysics PUBLIC cxx_std_17)

target_link_libraries(usdPhysics
    PUBLIC
        pxr::tf
        pxr::plug
        pxr::vt
        pxr::sdf
        pxr::trace
        pxr::usd
        pxr::usdGeom
        pxr::usdShade
        pxr::work
)

if(SKBUILD AND APPLE)
    set_target_properties(usdPhysics PROPERTIES INSTALL_RPATH "@loader_path")
elseif(SKBUILD AND NOT WIN32)
    set_target_properties(usdPhysics PROPERTIES INSTALL_RPATH "$ORIGIN")
elseif(NOT WIN32)
    set_target_properties(usdPhysics PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
endif()

if(BUILD_PYTHON_BINDINGS)
    target_sources(usdPhysics
        PRIVATE
            pxr/usdPhysics/moduleDeps.cpp
    )

    target_link_libraries(usdPhysics
        PUBLIC
            pxr::boost-python
    )

    add_subdirectory(python)
endif()

if (ENABLE_PRECOMPILED_HEADERS)
    target_precompile_headers(usdPhysics
        PRIVATE
            pxr/usdPhysics/pch.h
    )
endif()

if(MSVC)
    target_compile_options(usdPhysics PRIVATE /bigobj)
endif()

set_target_properties(usdPhysics
    PROPERTIES
        POSITION_INDEPENDENT_CODE ON
        OUTPUT_NAME "PxrUsdPhysics"
)

target_compile_definitions(usdPhysics
    PRIVATE
        USDPHYSICS_EXPORTS=1
        MFB_PACKAGE_MODULE=UsdPhysics
        MFB_PACKAGE_NAME=usdPhysics
        MFB_ALT_PACKAGE_NAME=usdPhysics
)

if(SKBUILD)
    set(_lib_prefix "../../.libs/")
    set(_build_dir "../pluginfo/usdPhysics/resources")
else()
    set(_lib_prefix "../../")
    set(_build_dir "usd/usdPhysics/resources")
endif()

set(PLUG_INFO_LIBRARY_PATH "${_lib_prefix}$<TARGET_FILE_NAME:usdPhysics>")
configure_file(pxr/usdPhysics/plugInfo.json plugInfo.json @ONLY)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:usdPhysics>/usd/usdPhysics/resources/plugInfo_$<CONFIG>.json"
    INPUT "${CMAKE_CURRENT_BINARY_DIR}/plugInfo.json"
)

# The schema registry reads generatedSchema.usda next to plugInfo.json.
add_custom_command(TARGET usdPhysics POST_BUILD
    COMMAND "${CMAKE_COMMAND}" -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/pxr/usdPhysics/generatedSchema.usda"
        "$<TARGET_FILE_DIR:usdPhysics>/usd/usdPhysics/resources/generatedSchema.usda"
)

install(
    FILES "$<TARGET_FILE_DIR:usdPhysics>/usd/usdPhysics/resources/plugInfo_$<CONFIG>.json"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
    RENAME plugInfo.json
)

install(
    FILES pxr/usdPhysics/generatedSchema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
)

install(
    FILES pxr/usdPhysics/schema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}/usdPhysics"
)

target_sources(usdPhysics
    PUBLIC
        FILE_SET public_headers
        TYPE HEADERS
        BASE_DIRS
            ${CMAKE_CURRENT_SOURCE_DIR}
            ${CMAKE_CURRENT_BINARY_DIR}
        FILES
            ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdPhysics/pxr.h
            pxr/usdPhysics/api.h
            pxr/usdPhysics/articulationRootAPI.h
            pxr/usdPhysics/collisionAPI.h
            pxr/usdPhysics/collisionGroup.h
            pxr/usdPhysics/distanceJoint.h
            pxr/usdPhysics/driveAPI.h
            pxr/usdPhysics/filteredPairsAPI.h
            pxr/usdPhysics/fixedJoint.h
            pxr/usdPhysics/joint.h
            pxr/usdPhysics/limitAPI.h
            pxr/usdPhysics/massAPI.h
            pxr/usdPhysics/massProperties.h
            pxr/usdPhysics/materialAPI.h
            pxr/usdPhysics/meshCollisionAPI.h
            pxr/usdPhysics/metrics.h
            pxr/usdPhysics/parseDesc.h
            pxr/usdPhysics/parseUtils.h
            pxr/usdPhysics/prismaticJoint.h
            pxr/usdPhysics/revoluteJoint.h
            pxr/usdPhysics/rigidBodyAPI.h
            pxr/usdPhysics/scene.h
            pxr/usdPhysics/sphericalJoint.h
            pxr/usdPhysics/tokens.h
)

install(
    TARGETS usdPhysics EXPORT ${PROJECT_NAME}
    FILE_SET public_headers
    RUNTIME DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

install(EXPORT ${PROJECT_NAME}
    FILE pxr-usd-physics-targets.cmake
    NAMESPACE pxr::
    DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/cmake/pxr-usd-physics
)
