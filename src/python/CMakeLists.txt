add_library(pyUsdPhysics SHARED
    module.cpp
    wrapArticulationRootAPI.cpp
    wrapCollisionAPI.cpp
    wrapCollisionGroup.cpp
    wrapDistanceJoint.cpp
    wrapDriveAPI.cpp
    wrapFilteredPairsAPI.cpp
    wrapFixedJoint.cpp
    wrapJoint.cpp
    wrapLimitAPI.cpp
    wrapMassAPI.cpp
    wrapMaterialAPI.cpp
    wrapMeshCollisionAPI.cpp
    wrapMetrics.cpp
    wrapParseUtils.cpp
    wrapPrismaticJoint.cpp
    wrapRevoluteJoint.cpp
    wrapRigidBodyAPI.cpp
    wrapScene.cpp
    wrapSphericalJoint.cpp
    wrapTokens.cpp
)

set_target_properties(pyUsdPhysics
    PROPERTIES
        PREFIX ""
        OUTPUT_NAME _usdPhysics
        RUNTIME_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdPhysics"
        LIBRARY_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdPhysics"
        ARCHIVE_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdPhysics"
        POSITION_INDEPENDENT_CODE ON
)

target_include_directories(pyUsdPhysics
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

target_link_libraries(pyUsdPhysics
    PUBLIC
        usdPhysics
        pxr::boost-python
)

if(NOT WIN32)
    set(_rpath_prefix "$ORIGIN")
    if(APPLE)
        set(_rpath_prefix "@loader_path")
    endif()

    if(SKBUILD)
        set(_pyUsdPhysics_rpath "${_rpath_prefix}/../.libs")
    else()
        file(RELATIVE_PATH _pyUsdPhysics_libdir_rel
            "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdPhysics"
            "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}"
        )
        set(_pyUsdPhysics_rpath "${_rpath_prefix}/${_pyUsdPhysics_libdir_rel}")
    endif()

    set_target_properties(pyUsdPhysics PROPERTIES INSTALL_RPATH "${_pyUsdPhysics_rpath}")
    if(NOT SKBUILD)
        set_target_properties(pyUsdPhysics PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
    endif()
endif()

if(WIN32)
    set_target_properties(pyUsdPhysics PROPERTIES SUFFIX ".pyd")
elseif(APPLE)
    set_target_properties(pyUsdPhysics PROPERTIES SUFFIX ".so")
endif()

if(MSVC)
    target_compile_options(pyUsdPhysics PRIVATE /bigobj)
endif()

target_compile_definitions(
    pyUsdPhysics
    PRIVATE
        BOOST_BIND_GLOBAL_PLACEHOLDERS
        BOOST_PYTHON_NO_PY_SIGNATURES
        MFB_PACKAGE_MODULE=UsdPhysics
        MFB_PACKAGE_NAME=usdPhysics
        MFB_ALT_PACKAGE_NAME=usdPhysics
)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:pyUsdPhysics>/__init__.py"
    INPUT "__init__.py"
)

install(
    TARGETS pyUsdPhysics EXPORT ${PROJECT_NAME}
    LIBRARY DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdPhysics
    RUNTIME DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdPhysics
)
install(
    FILES __init__.py
    DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdPhysics
)
