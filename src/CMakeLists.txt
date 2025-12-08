cmake_minimum_required(VERSION 3.5)

project(CloudViewer)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# init qt
set(CMAKE_AUTOMOC ON) # for meta object compiler
set(CMAKE_AUTORCC ON) # resource files
set(CMAKE_AUTOUIC ON) # UI files

#set Qt5 Path
set(OPENNI2_INCLUDE_DIR "D:/usoftware/OpenNI2/Include")
set(OPENNI2_LIBRARY "D:/usoftware/OpenNI2/Lib/OpenNI2.lib")
set(PCL_DIR "D:/usoftware/PCL 1.9.1/cmake")
set(QHULL_LIBRARY "D:/usoftware/PCL 1.9.1/3rdParty/Qhull/lib/qhullstatic.lib")
set(QHULL_LIBRARY_DEBUG "D:/usoftware/PCL 1.9.1/3rdParty/Qhull/lib/qhullstatic_d.lib")
set(Qt5Core_DIR "D:/usoftware/Qt5.14.2/5.14.2/msvc2017_64/lib/cmake/Qt5Core")
set(Qt5Gui_DIR "D:/usoftware/Qt5.14.2/5.14.2/msvc2017_64/lib/cmake/Qt5Gui")
set(Qt5Sql_DIR "D:/usoftware/Qt5.14.2/5.14.2/msvc2017_64/lib/cmake/Qt5Sql")
set(Qt5Widgets_DIR "D:/usoftware/Qt5.14.2/5.14.2/msvc2017_64/lib/cmake/Qt5Widgets")
set(Qt5_DIR  "D:/usoftware/Qt5.14.2/5.14.2/msvc2017_64/lib/cmake/Qt5") 
set(VTK_DIR  "D:/usoftware/PCL 1.9.1/3rdParty/VTK/lib/cmake/vtk-8.1") 


# find package
find_package(Qt5 REQUIRED Widgets)
find_package(PCL 1.7.1 REQUIRED)

include_directories(${PCL_INCLUDE_DIRS})
link_directories(${PCL_LIBRARY_DIRS})
add_definitions(${PCL_DEFINITIONS})

# find source files, header files and ui files
# aux_source_directory(. DIR_SRCS)
file(GLOB_RECURSE DIR_SRCS    ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp)
file(GLOB_RECURSE DIR_HEADERS ${CMAKE_CURRENT_SOURCE_DIR}/*.h)
file(GLOB_RECURSE DIR_UIS     ${CMAKE_CURRENT_SOURCE_DIR}/*.ui)

# add resource
set(RESOURCE ${CMAKE_CURRENT_SOURCE_DIR}/CloudViewer.qrc)
qt5_add_resources(RESOURCE_ADDED ${RESOURCE})

add_executable(${PROJECT_NAME}
    ${DIR_SRCS}
    ${DIR_HEADERS}
    ${DIR_UIS}
    ${RESOURCE_ADDED}
)

target_link_libraries(${PROJECT_NAME}
    ${PCL_LIBRARIES}
    Qt5::Widgets
)
