set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-fno-rtti>)
find_package(cxx REQUIRED CONFIG)
add_subdirectory(external)
set(ZNN_PLUGIN_SUPPORT_SOURCES
    process/self.cpp
    process/maps.cpp
    process/dup_maps.cpp
    process/bti.cpp
    process/code_patch.cpp
    process/code_protect.cpp
    process/code_write.cpp
    process/mem_query.cpp
    process/got_patch.cpp
    hook/plt_elf_maps.cpp
    hook/plt_elf_scan.cpp
    hook/plt_elf_aps2.cpp
)
add_library(zn_plugin_support STATIC ${ZNN_PLUGIN_SUPPORT_SOURCES})
target_compile_options(zn_plugin_support PRIVATE -fexceptions -funwind-tables)
target_include_directories(zn_plugin_support PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(zn_plugin_support PUBLIC cxx::cxx)

set(ZNN_COMMON_RUNTIME_LIBS log dl zn_plugin_support c++abi unwind)

foreach (kind IN LISTS PLUGIN_KINDS)
    set(target_name "zn_${kind}_baaadhook")
    add_library(${target_name} SHARED
        hook/backend/baaadhook_${kind}.cpp
        hook/plugin_bind.cpp
        "${ZNN_METADATA_DIR}/${kind}.cpp"
    )
    set_target_properties(${target_name} PROPERTIES
        OUTPUT_NAME "${kind}_baaadhook"
        LIBRARY_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/dist/${ANDROID_ABI}"
    )
    set(version_script "${CMAKE_CURRENT_SOURCE_DIR}/hook/${kind}_plugin.map")
    target_link_libraries(${target_name} PRIVATE baaadhook ${ZNN_COMMON_RUNTIME_LIBS})
    target_link_options(${target_name} PRIVATE
        -Wl,-z,max-page-size=16384
        -Wl,-z,common-page-size=16384
        -Wl,--undefined=znn_plugin_metadata
        -Wl,-z,nodelete
        -Wl,--exclude-libs,ALL
        "-Wl,--version-script=${version_script}"
    )
    set_property(TARGET ${target_name} APPEND PROPERTY LINK_DEPENDS "${version_script}")
    target_compile_options(${target_name} PRIVATE -Wall -Wextra -fvisibility=hidden -fvisibility-inlines-hidden)
    target_compile_options(${target_name} PRIVATE -funwind-tables)
    target_link_options(${target_name} PRIVATE -Wl,--eh-frame-hdr)
    if (CMAKE_STRIP)
        add_custom_command(TARGET ${target_name} POST_BUILD
            COMMAND "${CMAKE_STRIP}" --strip-unneeded "$<TARGET_FILE:${target_name}>"
            VERBATIM)
    endif ()
    list(APPEND ZNN_PLUGIN_TARGETS ${target_name})
endforeach ()

add_custom_target(plugins ALL DEPENDS ${ZNN_PLUGIN_TARGETS})
