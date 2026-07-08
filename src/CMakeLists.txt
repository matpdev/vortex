# =============================================================================
# =============================================================================
# CMakeLists.txt — Target principal de vortex
# =============================================================================
# Layout ativo: two-root
# Para detalhes sobre o layout, veja o CMakeLists.txt raiz.
# =============================================================================

# ── Executável ────────────────────────────────────────────────────────────────

find_package(CLI11                CONFIG REQUIRED)
find_package(fmt                  CONFIG REQUIRED)
find_package(spdlog               CONFIG REQUIRED)
find_package(unofficial-sqlite3   CONFIG REQUIRED)

add_executable(${PROJECT_NAME}
    main.cpp
    # Adicione outros arquivos .cpp aqui conforme o projeto crescer.
)

target_include_directories(${PROJECT_NAME}
    PRIVATE
        $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(${PROJECT_NAME}
    PRIVATE
        project_warnings
        CLI11::CLI11
        fmt::fmt
        spdlog::spdlog
        unofficial::sqlite3::sqlite3
)

set_target_properties(${PROJECT_NAME} PROPERTIES
    CXX_STANDARD          20
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS        OFF
)
