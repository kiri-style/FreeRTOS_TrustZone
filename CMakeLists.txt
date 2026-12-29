cmake_minimum_required(VERSION 3.25)

set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)

set(CMAKE_C_COMPILER arm-none-eabi-gcc)
set(CMAKE_ASM_COMPILER arm-none-eabi-gcc)
set(CMAKE_OBJCOPY arm-none-eabi-objcopy)
set(CMAKE_SIZE arm-none-eabi-size)

project(FreeRTOS_TrustZone C ASM)

enable_language(C ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(PROJECT_ROOT "${CMAKE_CURRENT_SOURCE_DIR}")
set(FREERTOS_ROOT "$ENV{HOME}/STM32Cube/Repository/FreeRTOS-Kernel")

if(NOT EXISTS "${FREERTOS_ROOT}/tasks.c")
    message(FATAL_ERROR "FreeRTOS V11.2.0 repository not found at ${FREERTOS_ROOT}")
endif()

set(ARCH_FLAGS
    -mcpu=cortex-m33
    -mthumb
    -mfpu=fpv5-sp-d16
    -mfloat-abi=hard
)

set(COMMON_C_FLAGS
    ${ARCH_FLAGS}
    -std=gnu11
    -g3
    -DDEBUG
    -DUSE_HAL_DRIVER
    -DSTM32L552xx
    -ffunction-sections
    -fdata-sections
    -Wall
)

set(HAL_SOURCES
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_cortex.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_dma.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_dma_ex.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_exti.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_flash.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_flash_ex.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_flash_ramfunc.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_gpio.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_i2c.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_i2c_ex.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_icache.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_pwr.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_pwr_ex.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_rcc.c"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Src/stm32l5xx_hal_rcc_ex.c"
)

set(COMMON_INCLUDES
    "${PROJECT_ROOT}/Drivers/CMSIS/Include"
    "${PROJECT_ROOT}/Drivers/CMSIS/Device/ST/STM32L5xx/Include"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Inc"
    "${PROJECT_ROOT}/Drivers/STM32L5xx_HAL_Driver/Inc/Legacy"
)

set(SECURE_OUTPUT_DIR "${CMAKE_BINARY_DIR}")
set(NONSECURE_OUTPUT_DIR "${CMAKE_BINARY_DIR}")
set(SECURE_IMPLIB "${CMAKE_BINARY_DIR}/secure_nsclib.o")

# Secure image
set(SECURE_SOURCES
    "${PROJECT_ROOT}/Secure/Core/Src/main.c"
    "${PROJECT_ROOT}/Secure/Core/Src/secure_nsc.c"
    "${PROJECT_ROOT}/Secure/Core/Src/stm32l5xx_hal_msp.c"
    "${PROJECT_ROOT}/Secure/Core/Src/stm32l5xx_it.c"
    "${PROJECT_ROOT}/Secure/Core/Src/syscalls.c"
    "${PROJECT_ROOT}/Secure/Core/Src/sysmem.c"
    "${PROJECT_ROOT}/Secure/Core/Src/system_stm32l5xx_s.c"
    "${PROJECT_ROOT}/Secure/Core/Startup/startup_stm32l552zetxq.s"
    ${HAL_SOURCES}
)

list(APPEND SECURE_SOURCES
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/secure/secure_context.c"
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/secure/secure_context_port.c"
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/secure/secure_heap.c"
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/secure/secure_init.c"
)

add_executable(FreeRTOS_TrustZone_Secure ${SECURE_SOURCES})
set_target_properties(FreeRTOS_TrustZone_Secure PROPERTIES
    OUTPUT_NAME "FreeRTOS_TrustZone_Secure"
    SUFFIX ".elf"
    RUNTIME_OUTPUT_DIRECTORY "${SECURE_OUTPUT_DIR}"
)

target_compile_options(FreeRTOS_TrustZone_Secure PRIVATE
    ${COMMON_C_FLAGS}
    -mcmse
)

target_include_directories(FreeRTOS_TrustZone_Secure PRIVATE
    "${PROJECT_ROOT}/Secure/Core/Inc"
    "${PROJECT_ROOT}/Secure_nsclib"
    "${PROJECT_ROOT}/NonSecure/Core/Inc"
    ${COMMON_INCLUDES}
    "${FREERTOS_ROOT}/include"
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/secure"
)

target_link_options(FreeRTOS_TrustZone_Secure PRIVATE
    ${ARCH_FLAGS}
    -mcmse
    --specs=nano.specs
    --specs=nosys.specs
    -static
    "-T${PROJECT_ROOT}/Secure/STM32L552ZETXQ_FLASH.ld"
    -Wl,-Map=${CMAKE_BINARY_DIR}/FreeRTOS_TrustZone_Secure.map
    -Wl,--gc-sections
    -Wl,--cmse-implib
    -Wl,--out-implib=${SECURE_IMPLIB}
)

target_link_libraries(FreeRTOS_TrustZone_Secure PRIVATE
    -Wl,--start-group
    c
    m
    -Wl,--end-group
)

add_custom_command(
    OUTPUT "${SECURE_IMPLIB}"
    COMMAND "${CMAKE_COMMAND}" -E touch_nocreate "${SECURE_IMPLIB}"
    DEPENDS FreeRTOS_TrustZone_Secure
    COMMENT "Verifying Secure CMSE import library"
)

add_custom_target(secure_implib DEPENDS "${SECURE_IMPLIB}")

# Non-secure image
set(NONSECURE_SOURCES
    "${PROJECT_ROOT}/NonSecure/Core/Src/main.c"
    "${PROJECT_ROOT}/NonSecure/Core/Src/stm32l5xx_hal_msp.c"
    "${PROJECT_ROOT}/NonSecure/Core/Src/stm32l5xx_it.c"
    "${PROJECT_ROOT}/NonSecure/Core/Src/syscalls.c"
    "${PROJECT_ROOT}/NonSecure/Core/Src/sysmem.c"
    "${PROJECT_ROOT}/NonSecure/Core/Src/system_stm32l5xx_ns.c"
    "${PROJECT_ROOT}/NonSecure/Core/Startup/startup_stm32l552zetxq.s"
    ${HAL_SOURCES}
)

list(APPEND NONSECURE_SOURCES
    "${FREERTOS_ROOT}/tasks.c"
    "${FREERTOS_ROOT}/queue.c"
    "${FREERTOS_ROOT}/list.c"
    "${FREERTOS_ROOT}/event_groups.c"
    "${FREERTOS_ROOT}/stream_buffer.c"
    "${FREERTOS_ROOT}/portable/MemMang/heap_4.c"
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/non_secure/port.c"
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/non_secure/portasm.c"
)

add_executable(FreeRTOS_TrustZone_NonSecure ${NONSECURE_SOURCES})
set_target_properties(FreeRTOS_TrustZone_NonSecure PROPERTIES
    OUTPUT_NAME "FreeRTOS_TrustZone_NonSecure"
    SUFFIX ".elf"
    RUNTIME_OUTPUT_DIRECTORY "${NONSECURE_OUTPUT_DIR}"
)

target_compile_options(FreeRTOS_TrustZone_NonSecure PRIVATE
    ${COMMON_C_FLAGS}
)

target_include_directories(FreeRTOS_TrustZone_NonSecure PRIVATE
    "${PROJECT_ROOT}/NonSecure/Core/Inc"
    "${PROJECT_ROOT}/Secure_nsclib"
    ${COMMON_INCLUDES}
    "${FREERTOS_ROOT}/include"
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/non_secure"
    "${FREERTOS_ROOT}/portable/GCC/ARM_CM33/secure"
)

add_dependencies(FreeRTOS_TrustZone_NonSecure FreeRTOS_TrustZone_Secure secure_implib)

target_link_options(FreeRTOS_TrustZone_NonSecure PRIVATE
    ${ARCH_FLAGS}
    --specs=nano.specs
    --specs=nosys.specs
    -static
    "-T${PROJECT_ROOT}/NonSecure/STM32L552ZETXQ_FLASH.ld"
    -Wl,-Map=${CMAKE_BINARY_DIR}/FreeRTOS_TrustZone_NonSecure.map
    -Wl,--gc-sections
)

target_link_libraries(FreeRTOS_TrustZone_NonSecure PRIVATE
    "${SECURE_IMPLIB}"
    -Wl,--start-group
    c
    m
    -Wl,--end-group
)

add_custom_target(firmware
    DEPENDS FreeRTOS_TrustZone_Secure FreeRTOS_TrustZone_NonSecure
)
