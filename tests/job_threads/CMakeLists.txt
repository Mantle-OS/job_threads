cmake_minimum_required(VERSION 3.25)

option(JOB_TEST_BENCHMARKS "Build and run benchmarks (Release only)" ON)
option(JOB_CI_BUILD "Build for continuous integration" OFF)

add_executable(test_job_threads
    main.cpp
    ../test_spin_till.h
    test_job_semaphore.cpp
    test_job_thread.cpp
    test_task_queue.cpp
    test_thread_pool.cpp
    test_thread_watcher.cpp
    test_async_event_loop.cpp
    test_job_io_async_thread.cpp
    test_parallels.cpp
    test_rr_sched.cpp
    test_ws_sched.cpp
    test_sporadic_sched.cpp
    test_actors.cpp
    test_graph.cpp
    test_job_pipeline.cpp
    test_bfs.cpp
    test_dijkstra.cpp
    test_branch_and_bound.cpp
)

if(CMAKE_BUILD_TYPE STREQUAL "Release" AND JOB_TEST_BENCHMARKS)
    message(STATUS "Building benchmarks into tests")
    target_compile_definitions(test_job_threads PRIVATE JOB_TEST_BENCHMARKS)
elseif(JOB_TEST_BENCHMARKS)
    message(STATUS "Benchmarks require a Release build")
else()
    message(STATUS "Benchmarks disabled")
endif()

target_compile_options(test_job_threads PRIVATE
    -freflection
    -fcontracts
)

target_link_options(test_job_threads PRIVATE
    -fcontracts
)

set_target_properties(test_job_threads PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(test_job_threads PRIVATE
    Catch2::Catch2WithMain
    atomic
    Threads::Threads
    Job::Threads
)

add_test(NAME job_threads COMMAND test_job_threads)