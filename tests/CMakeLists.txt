include(ProcessorCount)
ProcessorCount(KR32_TEST_JOBS)
if(KR32_TEST_JOBS EQUAL 0)
    set(KR32_TEST_JOBS 8)
endif()

set(KR32_TEST_SOURCES
    unit/test_main.cpp
    unit/test_encoding.cpp
    unit/test_golden_vectors.cpp
    unit/test_version.cpp
    unit/test_machine.cpp
    unit/test_privilege.cpp
    unit/test_fp.cpp
    unit/test_matrix.cpp
    unit/test_container.cpp
    unit/test_terminal.cpp
    unit/test_graphics.cpp
    unit/test_guest_headers.cpp
    unit/test_embedded_os.cpp
    unit/test_fault_report.cpp)

add_executable(kr32_tests ${KR32_TEST_SOURCES})

target_link_libraries(kr32_tests PRIVATE
    kr32_core
    kr32_dis
    kr32_container
    kr32_debug
    kr32_vm
    kr32_os_images
    krc::toolchain
    kr32_warnings)
target_compile_definitions(kr32_tests PRIVATE
    KR32_HAS_EMBEDDED_OS=$<BOOL:${KR32_EMBED_OS}>
    KR32_SOURCE_DIR="${CMAKE_SOURCE_DIR}"
    KR32_TEST_KRC_SYSROOT="${KRC_SYSROOT}"
    KR32_TEST_KRC_RUNTIME_DIR="${KRC_KR32_RUNTIME_DIR}")
target_include_directories(kr32_tests SYSTEM PRIVATE "${CMAKE_SOURCE_DIR}/third_party")
target_include_directories(kr32_tests PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_compile_features(kr32_tests PRIVATE cxx_std_20)

if(TARGET kr32_ui)
    target_sources(kr32_tests PRIVATE unit/test_ui.cpp)
    target_link_libraries(kr32_tests PRIVATE kr32_ui)
    add_test(NAME unit_test_ui
        COMMAND kr32_tests "--source-file=*test_ui.cpp")
    set_tests_properties(unit_test_ui PROPERTIES
        LABELS "unit"
        # The codegen buckets are CPU-heavy: test_cxx_codegen_2 alone takes about 214 s
# and crosses 300 s when several buckets run in parallel on a busy machine. This
# is a watchdog, not an assertion, so leave room for the slowest bucket.
TIMEOUT 600)
    if(WIN32 AND TARGET SDL2::SDL2)
        add_custom_command(TARGET kr32_tests POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_if_different
                "$<TARGET_FILE:SDL2::SDL2>"
                "$<TARGET_FILE_DIR:kr32_tests>")
    endif()
endif()

# doctest 2.4.11 includes <ciso646>, which libstdc++ 15 flags with #warning.
# It is a dependency diagnostics issue, not a KR32 warning.
if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    target_compile_options(kr32_tests PRIVATE "-Wno-#warnings")
endif()

# Register each test translation unit separately so `ctest -j` can run the
# independent suites in parallel. doctest's --source-file filter selects the
# cases compiled from that file; this avoids a monolithic 4-5 minute `unit`.
foreach(test_source IN LISTS KR32_TEST_SOURCES)
    if(test_source STREQUAL "unit/test_main.cpp")
        continue()
    endif()
    get_filename_component(test_name "${test_source}" NAME_WE)
    add_test(NAME "unit_${test_name}"
        COMMAND kr32_tests "--source-file=*${test_name}.cpp")
    set_tests_properties("unit_${test_name}" PROPERTIES
        LABELS "unit"
        # The codegen buckets are CPU-heavy: test_cxx_codegen_2 alone takes about 214 s
# and crosses 300 s when several buckets run in parallel on a busy machine. This
# is a watchdog, not an assertion, so leave room for the slowest bucket.
TIMEOUT 600)
endforeach()

# krc-built images for the examples. No test invokes `kr32 build`; the image is
# produced once at build time by the installed krc package.
kr32_add_test_image(hello_c ${CMAKE_SOURCE_DIR}/examples/hello.c FALSE)
kr32_add_test_image(hello_cxx ${CMAKE_SOURCE_DIR}/examples/hello.cpp TRUE)
kr32_add_test_image(cxx_libc ${CMAKE_SOURCE_DIR}/examples/cxx_libc.cpp TRUE)
kr32_add_test_image(matrix_cxx ${CMAKE_SOURCE_DIR}/examples/matrix.cpp TRUE)
kr32_add_test_image(balanced_tree_cxx ${CMAKE_SOURCE_DIR}/examples/balanced-tree.cpp TRUE)
kr32_add_test_image(cxx_tls ${CMAKE_SOURCE_DIR}/examples/cxx_tls.cpp TRUE)
kr32_add_test_image(types_c ${CMAKE_SOURCE_DIR}/examples/types.c FALSE)
kr32_add_test_image(floats_c ${CMAKE_SOURCE_DIR}/examples/floats.c FALSE)
kr32_add_test_image(varargs_c ${CMAKE_SOURCE_DIR}/examples/varargs.c FALSE)
kr32_add_test_image(libc_c ${CMAKE_SOURCE_DIR}/examples/libc-test.c FALSE)
kr32_add_test_image(strings_c ${CMAKE_SOURCE_DIR}/examples/strings.c FALSE)
kr32_add_test_image(binarytree_c ${CMAKE_SOURCE_DIR}/examples/binarytree.c FALSE)
kr32_add_test_image(fileio_c ${CMAKE_SOURCE_DIR}/examples/fileio.c FALSE)
kr32_add_test_image(trap_null ${CMAKE_SOURCE_DIR}/tests/fixtures/trap_null.c FALSE)
kr32_add_mixed_test_image(trap_frameless ${CMAKE_SOURCE_DIR}/tests/fixtures/trap_frameless.c
    ${CMAKE_SOURCE_DIR}/tests/fixtures/trap_frameless.s)

add_test(NAME cli_version COMMAND $<TARGET_FILE:kr32> version)
set_tests_properties(cli_version PROPERTIES
    PASS_REGULAR_EXPRESSION "kr32 0\\.3\\.0")

add_test(NAME cli_help COMMAND $<TARGET_FILE:kr32> help)
set_tests_properties(cli_help PROPERTIES
    PASS_REGULAR_EXPRESSION "Usage:")

add_test(NAME run_c_hello
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/hello_c.kr32)
set_tests_properties(run_c_hello PROPERTIES
    PASS_REGULAR_EXPRESSION "Hello, KR32!")

# A zero budget is unlimited, so this run reaches the guest's halt instead of
# stopping before the first instruction.
add_test(NAME run_c_hello_zero_budget
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/hello_c.kr32 --max-steps 0)
set_tests_properties(run_c_hello_zero_budget PROPERTIES
    PASS_REGULAR_EXPRESSION "HALTED exit=0")

# The fault report: the access shape, the faulting instruction named from the
# container's own debug info, and the caller chain. A null load is a general
# protection fault at address 0. The fault exits non-zero, so the match is what
# the row asserts; CTest does not fail on the exit code when it is set.
add_test(NAME kr32_trap_address
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/trap_null.kr32)
set_tests_properties(kr32_trap_address PROPERTIES
    PASS_REGULAR_EXPRESSION "FAULT general-protection vector=5 PC=0x[0-9A-F]+ address=0x00000000 code=0x0 \\(reading 4 bytes\\)")

add_test(NAME kr32_trap_label
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/trap_null.kr32)
set_tests_properties(kr32_trap_label PROPERTIES
    PASS_REGULAR_EXPRESSION "boom\\+0x")

add_test(NAME kr32_trap_stack
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/trap_null.kr32)
set_tests_properties(kr32_trap_stack PROPERTIES
    PASS_REGULAR_EXPRESSION "#1 0x[0-9A-F]+  main\\+0x")

# A hand-written helper with no prologue leaves FP zero, so the frame chain
# yields one frame; the scan must recover the return address that CALL pushed
# and label it from the compiled caller's range.
add_test(NAME kr32_trap_scan
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/trap_frameless.kr32)
set_tests_properties(kr32_trap_scan PROPERTIES
    PASS_REGULAR_EXPRESSION "scan from sp=0x[0-9A-F]+")

add_test(NAME kr32_trap_scan_candidate
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/trap_frameless.kr32)
set_tests_properties(kr32_trap_scan_candidate PROPERTIES
    PASS_REGULAR_EXPRESSION "main\\+0x[0-9A-F]+  \\(candidate\\)")

add_test(NAME run_cxx_demo
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/hello_cxx.kr32)
set_tests_properties(run_cxx_demo PROPERTIES PASS_REGULAR_EXPRESSION "HALTED exit=42")

add_test(NAME run_cxx_libc
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/cxx_libc.kr32)
set_tests_properties(run_cxx_libc PROPERTIES
    PASS_REGULAR_EXPRESSION "C\\+\\+ via C libc: shared libc")

add_test(NAME run_cxx_matrix
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/matrix_cxx.kr32)
set_tests_properties(run_cxx_matrix PROPERTIES
    PASS_REGULAR_EXPRESSION "HALTED exit=42")

add_test(NAME run_cxx_balanced_tree
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/balanced_tree_cxx.kr32)
set_tests_properties(run_cxx_balanced_tree PROPERTIES
    PASS_REGULAR_EXPRESSION "Engineers in sorted order \\(30\\)")

add_test(NAME run_cxx_tls
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/cxx_tls.kr32)
set_tests_properties(run_cxx_tls PROPERTIES
    PASS_REGULAR_EXPRESSION "HALTED exit=42")

add_test(NAME build_c_hello
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/hello_c.kr32)
set_tests_properties(build_c_hello PROPERTIES PASS_REGULAR_EXPRESSION "Hello, KR32!")

add_test(NAME build_c_types
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/types_c.kr32)
set_tests_properties(build_c_types PROPERTIES
    PASS_REGULAR_EXPRESSION "unsigned int 10 squared = 100")

add_test(NAME run_c_floats_variadic
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/floats_c.kr32)
set_tests_properties(run_c_floats_variadic PROPERTIES
    PASS_REGULAR_EXPRESSION "fpCrazyTown result = -20.142857")

add_test(NAME build_c_varargs
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/varargs_c.kr32)
set_tests_properties(build_c_varargs PROPERTIES
    PASS_REGULAR_EXPRESSION "mixed varargs 4 \\+ 2.5 \\+ 1.25 = 7")

add_test(NAME build_c_libc
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/libc_c.kr32)
set_tests_properties(build_c_libc PROPERTIES PASS_REGULAR_EXPRESSION "heap walk=0")

add_test(NAME build_c_strings
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/strings_c.kr32)
set_tests_properties(build_c_strings PROPERTIES
    PASS_REGULAR_EXPRESSION "memmove: ababcd")

add_test(NAME build_c_binarytree
    COMMAND $<TARGET_FILE:kr32> vm ${KR32_TEST_IMAGE_DIR}/binarytree_c.kr32)
set_tests_properties(build_c_binarytree PROPERTIES
    PASS_REGULAR_EXPRESSION "AVL tree of engineers \\(height 6, 30 names\\)")

add_test(NAME debug_dump
    COMMAND $<TARGET_FILE:kr32> debug ${KR32_TEST_IMAGE_DIR}/hello_c.kr32)
set_tests_properties(debug_dump PROPERTIES
    PASS_REGULAR_EXPRESSION "function main")

add_test(NAME host_smoke
    COMMAND ${CMAKE_COMMAND}
        -DKR32=$<TARGET_FILE:kr32>
        -DIMAGE=${KR32_TEST_IMAGE_DIR}/fileio_c.kr32
        -DBINARY_DIR=${CMAKE_BINARY_DIR}
        -P ${CMAKE_SOURCE_DIR}/cmake/RunHostSmoke.cmake)

add_test(NAME dap_smoke
    COMMAND ${CMAKE_COMMAND}
        -DKR32=$<TARGET_FILE:kr32>
        -DIMAGE=${KR32_TEST_IMAGE_DIR}/hello_c.kr32
        -DBINARY_DIR=${CMAKE_BINARY_DIR}
        -P ${CMAKE_SOURCE_DIR}/cmake/RunDapSmoke.cmake)

if(KR32_EMBED_OS)
    add_test(NAME run_os_embedded
        COMMAND ${CMAKE_COMMAND}
            -DKR32=$<TARGET_FILE:kr32>
            -DBINARY_DIR=${CMAKE_BINARY_DIR} -DSKIP_BUILD=1
            -P ${CMAKE_SOURCE_DIR}/cmake/RunOsEmbedded.cmake)
endif()

# The OS images are this build's own output, not a shipped pair.
set(KR32_OS_FIXTURE_DIR "${KR32_OS_IMAGE_DIR}")
add_test(NAME run_os_fixture
    COMMAND $<TARGET_FILE:kr32> os
            "${KR32_OS_FIXTURE_DIR}/kernel.kr32"
            --bios "${KR32_OS_FIXTURE_DIR}/bios.kr32"
            --max-steps 12000000 --serial-input "exit 0\n")
set_tests_properties(run_os_fixture PROPERTIES
    LABELS "integration"
    PASS_REGULAR_EXPRESSION "HALTED exit=0")

add_test(NAME boundary_clean
    COMMAND ${CMAKE_COMMAND}
        -DKR32_SCAN_DIR=${CMAKE_SOURCE_DIR}/src/ui
        -P ${CMAKE_SOURCE_DIR}/cmake/CheckPlatformBoundary.cmake)

add_test(NAME boundary_bad
    COMMAND ${CMAKE_COMMAND}
        -DKR32_SCAN_DIR=${CMAKE_SOURCE_DIR}/tests/boundary/bad_ui.cpp
        -P ${CMAKE_SOURCE_DIR}/cmake/CheckPlatformBoundary.cmake)
set_tests_properties(boundary_bad PROPERTIES WILL_FAIL TRUE)

if(KR32_BUILD_UI)
    add_test(NAME ui_smoke COMMAND $<TARGET_FILE:kr32> --smoke-ui)
    set_tests_properties(ui_smoke PROPERTIES
        ENVIRONMENT "SDL_VIDEODRIVER=dummy")

    add_test(NAME ui_headless
        COMMAND $<TARGET_FILE:kr32> gui --headless
            ${KR32_TEST_IMAGE_DIR}/hello_c.kr32
            --screenshot ${CMAKE_BINARY_DIR}/hello-ui.ppm)
    set_tests_properties(ui_headless PROPERTIES
        PASS_REGULAR_EXPRESSION "ui-render")

    add_test(NAME ui_headless_cxx
        COMMAND $<TARGET_FILE:kr32> gui --headless
            ${CMAKE_SOURCE_DIR}/examples/hello.cpp
            --screenshot ${CMAKE_BINARY_DIR}/hello-cxx-ui.ppm)
    set_tests_properties(ui_headless_cxx PROPERTIES
        PASS_REGULAR_EXPRESSION "ui-render")

    add_test(NAME ui_headless_os
        COMMAND $<TARGET_FILE:kr32> gui --os --embedded --headless
            --screenshot ${CMAKE_BINARY_DIR}/os-ui.ppm)
    set_tests_properties(ui_headless_os PROPERTIES
        PASS_REGULAR_EXPRESSION "ui-render")

    add_test(NAME ui_headless_os_files
        COMMAND $<TARGET_FILE:kr32> gui --os
            "${KR32_OS_FIXTURE_DIR}/kernel.kr32"
            --bios "${KR32_OS_FIXTURE_DIR}/bios.kr32" --headless
            --screenshot ${CMAKE_BINARY_DIR}/os-ui-files.ppm)
    set_tests_properties(ui_headless_os_files PROPERTIES
        PASS_REGULAR_EXPRESSION "ui-render")
endif()
# Convenience targets:
#   check-unit : only the doctest suites, parallel
#   check      : the whole CTest suite, parallel
add_custom_target(check-unit
    COMMAND ${CMAKE_CTEST_COMMAND} --test-dir ${CMAKE_BINARY_DIR} -C $<CONFIG> -L unit --output-on-failure -j${KR32_TEST_JOBS}
    DEPENDS kr32_tests
    USES_TERMINAL)
add_custom_target(check
    COMMAND ${CMAKE_CTEST_COMMAND} --test-dir ${CMAKE_BINARY_DIR} -C $<CONFIG> --output-on-failure -j${KR32_TEST_JOBS}
    DEPENDS kr32 kr32_tests
    USES_TERMINAL)
# The embedded OS images are build output. This row rebuilds them twice from the
# same sources and requires both builds, and the copy the VM embedded, to be
# identical: a nondeterministic OS build fails here rather than silently varying
# the kernel the VM carries.
if(KR32_CHECK_OS_IMAGES AND KR32_EMBED_OS)
    add_test(NAME kr32_os_images_match_source
        COMMAND ${CMAKE_COMMAND}
            -DKRC=${KRG_KRC}
            -DROOT=${CMAKE_SOURCE_DIR}
            -DSCRATCH=${CMAKE_BINARY_DIR}/os-repro
            -DOS_DIR=${KR32_OS_IMAGE_DIR}
            -P ${CMAKE_SOURCE_DIR}/cmake/CheckOsImages.cmake)
endif()
