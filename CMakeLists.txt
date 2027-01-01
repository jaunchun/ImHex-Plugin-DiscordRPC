cmake_minimum_required(VERSION 3.20)
set(CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/cmake)
project(ImHexPluginDiscordRPC)

include(ImHexSDK)

add_subdirectory(lib/discord-game-sdk)

add_imhex_plugin(
    NAME
        discord_rpc
    SOURCES
        source/discord_rpc_plugin.cpp
    INCLUDES
        include
    LIBRARIES
        discord_game_sdk
)

if (WIN32)
    target_link_libraries(discord_rpc PRIVATE LLVMDemangle)
endif ()

install(FILES ${CMAKE_DISCORD_GAME_SDK_LIB_PATH} DESTINATION .)
