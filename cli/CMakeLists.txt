cmake_minimum_required(VERSION 3.16)

project(AKFOC_CLI VERSION 0.1 LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

# _strdup is used in classroom_search.c, define _CRT_NONSTDC_NO_WARNINGS on MSVC
if(MSVC)
    add_definitions(-D_CRT_SECURE_NO_WARNINGS)
endif()

add_executable(AKFOC_CLI
    main.c
    auth.c
    date_selection.c
    timeslot_selection.c
    classroom_search.c
    booking_record.c
)
