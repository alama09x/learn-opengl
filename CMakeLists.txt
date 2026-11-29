cmake_minimum_required(VERSION 3.16)
project(OpenGLProject VERSION 1.0 LANGUAGES C CXX)

# Use C++17 (or C++20)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Silence macOS OpenGL deprecation warnings
if(APPLE)
    add_definitions(-DGL_SILENCE_DEPRECATION)
endif()

# ------------------------------------------------------------------------------
# 1. GLFW (Built from source in lib/glfw)
# ------------------------------------------------------------------------------
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_INSTALL OFF CACHE BOOL "" FORCE)

add_subdirectory(lib/glfw)

# ------------------------------------------------------------------------------
# 2. GLAD (Compiled as a static library from lib/glad)
# ------------------------------------------------------------------------------
add_library(glad STATIC lib/glad/src/glad.c)
target_include_directories(glad PUBLIC lib/glad/include)

# ------------------------------------------------------------------------------
# 3. Main Executable
# ------------------------------------------------------------------------------
# Automatically find all .cpp files in src/
file(GLOB_RECURSE SOURCES "src/*.cpp")

add_executable(${PROJECT_NAME} ${SOURCES})

# Include GLM (header-only) and your own src/ headers
target_include_directories(${PROJECT_NAME} PRIVATE 
    src
    lib/glm
)

# Link GLFW and GLAD
target_link_libraries(${PROJECT_NAME} PRIVATE 
    glfw 
    glad
)

# ------------------------------------------------------------------------------
# 4. Platform-Specific Frameworks (Required on macOS)
# ------------------------------------------------------------------------------
if(APPLE)
    target_link_libraries(${PROJECT_NAME} PRIVATE
        "-framework Cocoa"
        "-framework IOKit"
        "-framework CoreVideo"
        "-framework OpenGL"
    )
endif()