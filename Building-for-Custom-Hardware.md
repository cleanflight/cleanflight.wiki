#pragma once

#define TARGET_BOARD_IDENTIFIER "MYF1"
#define USBD_PRODUCT_STRING "MY_CUSTOM_FC"

#define USE_I2C

#define USE_GYRO
#define USE_ACC
#define USE_GYRO_MPU6050
#define USE_ACC_MPU6050

#define USE_PWM
#define USE_MOTOR

// Optional later
//#define USE_BARO
//#define USE_BARO_BMP280

// keep everything else off for now
#undef USE_MAG
#undef USE_GPS
#undef USE_RANGEFINDER
#undef USE_FLASHFS
#undef USE_TELEMETRY
#undef USE_ADC
