cmake_minimum_required(VERSION 3.22)
project(VkToy LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPERIMENTAL_CXX_MODULE_CMAKE_API ON)

# Vulkan SDK
find_package(Vulkan REQUIRED)

# Dependencies
add_subdirectory(external/vk-bootstrap)
add_subdirectory(external/VulkanMemoryAllocator)
add_subdirectory(external/slang)

include_directories(${Vulkan_INCLUDE_DIRS})

add_executable(VkToy
    src/main.cpp
 "src/Renderer.cpp")

target_include_directories(VkToy PRIVATE
    ${Vulkan_INCLUDE_DIRS}
    external/vk-bootstrap/src
    external/VulkanMemoryAllocator/include
    external/slang
)

target_link_libraries(VkToy PRIVATE
    Vulkan::Vulkan
    vk-bootstrap
    VulkanMemoryAllocator
    slang
)