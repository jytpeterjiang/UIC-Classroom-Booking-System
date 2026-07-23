cmake_minimum_required(VERSION 3.16)

project(AKFOC_UI VERSION 0.1 LANGUAGES CXX)

set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Widgets)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Widgets)

set(PROJECT_SOURCES
        src/main.cpp
        src/mainwindow.cpp
        src/mainwindow.h
        src/mainwindow.ui
)

if(${QT_VERSION_MAJOR} GREATER_EQUAL 6)
    qt_add_executable(AKFOC_UI
        MANUAL_FINALIZATION
        ${PROJECT_SOURCES}
        src/authenticator.h src/authenticator.cpp
        src/dateselector.h src/dateselector.cpp
        src/timeslotselector.h src/timeslotselector.cpp
        src/classroomsearcher.h src/classroomsearcher.cpp
        src/bookingrecorder.h src/bookingrecorder.cpp
        resources/Background.qrc

    )
# Define target properties for Android with Qt 6 as:
#    set_property(TARGET AKFOC_UI APPEND PROPERTY QT_ANDROID_PACKAGE_SOURCE_DIR
#                 ${CMAKE_CURRENT_SOURCE_DIR}/android)
# For more information, see https://doc.qt.io/qt-6/qt-add-executable.html#target-creation
else()
    if(ANDROID)
        add_library(AKFOC_UI SHARED
            ${PROJECT_SOURCES}
        )
# Define properties for Android with Qt 5 after find_package() calls as:
#    set(ANDROID_PACKAGE_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/android")
    else()
        add_executable(AKFOC_UI
            ${PROJECT_SOURCES}
        )
    endif()
endif()

target_link_libraries(AKFOC_UI PRIVATE Qt${QT_VERSION_MAJOR}::Widgets)

# Qt for iOS sets MACOSX_BUNDLE_GUI_IDENTIFIER automatically since Qt 6.1.
# If you are developing for iOS or macOS you should consider setting an
# explicit, fixed bundle identifier manually though.
if(${QT_VERSION} VERSION_LESS 6.1.0)
  set(BUNDLE_ID_OPTION MACOSX_BUNDLE_GUI_IDENTIFIER com.example.AKFOC_UI)
endif()
set_target_properties(AKFOC_UI PROPERTIES
    ${BUNDLE_ID_OPTION}
    MACOSX_BUNDLE_BUNDLE_VERSION ${PROJECT_VERSION}
    MACOSX_BUNDLE_SHORT_VERSION_STRING ${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
    MACOSX_BUNDLE TRUE
    WIN32_EXECUTABLE TRUE
)

include(GNUInstallDirs)
install(TARGETS AKFOC_UI
    BUNDLE DESTINATION .
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
install(FILES
    "${CMAKE_CURRENT_SOURCE_DIR}/src/account.txt"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/classroom_info.txt"
    DESTINATION ${CMAKE_INSTALL_BINDIR}
)

# 构建后自动复制数据文件到可执行文件目录
add_custom_command(TARGET AKFOC_UI POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/src/account.txt"
        $<TARGET_FILE_DIR:AKFOC_UI>/account.txt
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/src/classroom_info.txt"
        $<TARGET_FILE_DIR:AKFOC_UI>/classroom_info.txt
    COMMENT "Copying data files to build output..."
)

if(QT_VERSION_MAJOR EQUAL 6)
    qt_finalize_executable(AKFOC_UI)
endif()
