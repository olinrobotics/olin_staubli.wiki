# V+ and the Staubli
The [[Adept AWCII|Adept AWCII]] processing unit runs a language called Adept V+.

## V+ Reference
V+ Operating System Reference Guide ([link](http://www1.adept.com/main/KE/DATA/Archived/FALL_97/ENGLISH/V_OSRG.PDF))

V+ Language Reference Guide ([link](http://www1.adept.com/main/KE/DATA/Archived/FALL_97/ENGLISH/V_LRG.PDF))

## Basic commands
| V+ System Command                      | Result                                                                                |
|----------------------------------------|---------------------------------------------------------------------------------------|
| DISABLE DRY.RUN                        | The arm will move when move commands are issued                                       |
| ESTOP                                  | Stops motion and disables power to the arm                                            |
| ENABLE POWER                           | After the flashing green button on the controller is pressed, the arm will be powered |
| DRIVE <joint> <degrees> <speed>        | Move a given joint x degrees at %speed                                                |
| ABORT                                  | Kill the current running programs                                                     |