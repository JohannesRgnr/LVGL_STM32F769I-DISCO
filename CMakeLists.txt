cmake_minimum_required(VERSION 3.22)

#
# This file is generated only once,
# and is not re-generated if converter is called multiple times.
#
# User is free to modify the file as much as necessary
#

# Setup compiler settings
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)


# Define the build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

# Set the project name
set(CMAKE_PROJECT_NAME 769Disco_LVGL)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# Core project settings
project(${CMAKE_PROJECT_NAME})
message("Build type: " ${CMAKE_BUILD_TYPE})

# Enable CMake support for ASM and C languages
enable_language(C ASM)

# Create an executable object type
add_executable(${CMAKE_PROJECT_NAME}
        )

# Add STM32CubeMX generated sources
add_subdirectory(cmake/stm32cubemx)

# Link directories setup
target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined library search paths

)
FILE(GLOB_RECURSE LVGL_Sources CONFIGURE_DEPENDS Core/hal_stm_lvgl/*.c)

FILE(GLOB_RECURSE HAL_Sources   Drivers/BSP/Components/ft6x06/ft6x06.c
        Drivers/BSP/Components/otm8009a/otm8009a.c
        Drivers/BSP/STM32F769I-Discovery/stm32f769i_discovery.c
        Drivers/BSP/STM32F769I-Discovery/stm32f769i_discovery_ts.c
        Drivers/BSP/STM32F769I-Discovery/stm32f769i_discovery_lcd.c
        Drivers/BSP/STM32F769I-Discovery/stm32f769i_discovery_sdram.c
)


add_subdirectory(lvgl)

# Add sources to executable
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user sources here
        ${HAL_Sources}
        ${LVGL_Sources}
)

# Add include paths
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined include paths
        Drivers/BSP/STM32F769I-Discovery
        Drivers/BSP/Components/wm8994
        Drivers/BSP/Components/adv7533
        Drivers/BSP/Components/otm8009a
        Drivers/BSP/Components/nt35510
        Drivers/BSP/Components/ft6x06
        Drivers/CMSIS/Include
        Drivers/CMSIS/Core/Include
        Drivers/CMSIS/DSP/Include Drivers/CMSIS/Device/ST/STM32F7xx/Include
        lvgl
)

# Add project symbols (macros)
target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined symbols

)

# Remove wrong libob.a library dependency when using cpp files
list(REMOVE_ITEM CMAKE_C_IMPLICIT_LINK_LIBRARIES ob)

# Add linked libraries
target_link_libraries(${CMAKE_PROJECT_NAME}
    stm32cubemx
    m
    lvgl
    lvgl_demos
    # Add user defined libraries
)
