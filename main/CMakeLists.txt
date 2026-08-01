idf_component_register(
        SRCS 
                "bluetooth/bt_app_av.c"
                "bluetooth/bt_app_core.c"
                "bluetooth/main.c"

                "filter.c"
                "i2s.c"
                "volume.c"
                
        PRIV_REQUIRES 
                esp_driver_i2s 
                bt 
                nvs_flash 
                esp_ringbuf 
                esp_driver_dac
                esp_adc
                        
        INCLUDE_DIRS 
                "bluetooth"
                "."
)
