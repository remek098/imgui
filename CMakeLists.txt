# Core ImGui files
set(IMGUI_SOURCES
    imgui.cpp
    imgui_draw.cpp
    imgui_tables.cpp
    imgui_widgets.cpp
    imgui_demo.cpp
)

# Backend selection: Win32 + DirectX12
set(IMGUI_BACKEND_SOURCES
    backends/imgui_impl_win32.cpp
    backends/imgui_impl_dx12.cpp
)

# DX12 backend requires "imgui_impl_win32.h"
set(IMGUI_HEADERS
    backends/imgui_impl_win32.h
    backends/imgui_impl_dx12.h
)

add_library(imgui STATIC
    ${IMGUI_SOURCES}
    ${IMGUI_BACKEND_SOURCES}
    ${IMGUI_HEADERS}
)

target_include_directories(imgui PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/backends
)