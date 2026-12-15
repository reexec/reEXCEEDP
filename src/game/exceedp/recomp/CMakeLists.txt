if(REEXCEEDP_RECOMP_SRCS)
    add_library(reexceedp_recomp STATIC
        ${REEXCEEDP_RECOMP_SRCS}
    )
    target_include_directories(reexceedp_recomp PUBLIC
        $<BUILD_INTERFACE:${REEXCEEDP_GENERATED_DIR}>
        $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/third_party/psprecomp/include>
    )
    target_link_libraries(reexceedp_recomp PUBLIC
        reexceedp_recomp_abi
    )
    target_compile_definitions(reexceedp_recomp PRIVATE PSPRECOMP_LOOP_HOOK)
    if(REEXCEEDP_TRACE_GUEST)
        target_compile_definitions(reexceedp_recomp PRIVATE PSPRECOMP_TRACE)
    endif()
    if(MSVC)
        target_compile_options(reexceedp_recomp PRIVATE /W0 /MP /utf-8 /bigobj $<$<CONFIG:Release>:/Z7>)
        target_compile_definitions(reexceedp_recomp PRIVATE _CRT_SECURE_NO_WARNINGS)
    else()
        target_compile_options(reexceedp_recomp PRIVATE -w)
    endif()
endif()
