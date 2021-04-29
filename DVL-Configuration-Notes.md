DP600 System Configuration:

Mode DVL                            | ---

Sim 0                               | ---

CEPO 3                              | 3: 600 kHz 4 beam 20 degree piston  

CERECORD 0,0                        | 0,0: disable internal recording

CEAUTOSTART 3                       | 5: disable autostart

C232OUT 0                           | 0: disable 232 output

C422OUT 0                           | 0: disable 422 output

CMACOUT 0                           | ---

CUDPOUT 0                           | ---

CBTON[0] 1                          | 1: turn on bottom tracking 

CBTTBP[0] 0.13                      | 0.13s: create a pause between the Water Profile and Bottom Track ping

CBTFILT 0.000,0.000,10,1.000,0      | 0, 0: disable low pass filtering

CBTBL[0] 0.10,10.00                 | 0.1, 10.0: ignore distance for the Bottom Track ping

CBTST[0] 0.900,10.000,10.000        | 0.9: Correlation threshold

                                    | 10.0: Error Velocity threshold

                                    | 10.0: Velocity threshold

CWTON[0] 0                          | 0: disable water profiling

CWSSC 1,1,0,2                       | 1,1,0,2: internal calculation of sound speed (only need salinity input)

CWT 15.00                           | ---: use internal temperature sensor

CTD 0.00                            | ---: use internal pressure sensor

CWSS 1500.00                        | ---: use internal calibration

CHO 0.00,0.00,0.00                  | ---

CHS 1                               | ---

CTS 1                               | ---

CVSF[0] 1.000,1.000                 | ---: velocity scale factor (don't know)

C232B   9600,8,0,1                  | ---

C485B 115200,8,0,1                  | 115100,8,0,1: serial setting

C422B 115200,8,0,1                  | ---

C485G 0.05                          | --- ???

CTRIG 0,-1807677180                 | --- no trigger

COUTTRIG 0                          | ---