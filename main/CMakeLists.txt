idf_component_register(
        SRCS 
                "bluetooth/bt_app_av.c"
                "bluetooth/bt_app_core.c"
                "bluetooth/bt_init.c"

                "filter.c"
                "i2s.c"
                "volume.c"
                "main.c"

        PRIV_REQUIRES 
                esp_driver_i2s 
                bt 
                nvs_flash 
                esp_ringbuf 
                esp_driver_dac
                esp_adc
                driver
                        
        INCLUDE_DIRS 
                "bluetooth"
                "."
)
