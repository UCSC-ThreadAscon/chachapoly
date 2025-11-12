idf_component_register(SRCS "hello_world_main.c"
                       SRC_DIRS "ascon-c/crypto_aead/asonaead128/esp32"
                       PRIV_REQUIRES spi_flash mbedtls libsodium
                       INCLUDE_DIRS "include")
