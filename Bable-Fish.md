# Bibliography of Terms

[Bable Fish](https://www.youtube.com/watch?v=fmpP73-SHPQ)

### Hardware Abstraction Layer                          SYN(one aspect of the Presentation Layer)
                     Acts to standardize what a given APP has to do to when exchanging data from a common device like a printer. 
                      Which in reality presents a wide array of differences. 
                        THUS when printing, all the program need to know is I put my next line in this buffer, wait until it is 
                          empty and then send a new line.  The 'driver' installed for that printer does the rest. 

### lucky                                               SYN(Production Environment)                

                      The ultimate target computer, the one that gets to go up in the rocket. 

### ned                          --The SQL Instance--       SYN(Server)
                      The service the other devices report to ('Phone Home').  Reporting, Dashboarding, messaging 
                       and debugging techniques will be developed from here.
                           'Scaling Out' this may be is a bottle neck, and we may have to tune or trim our DataStream,
                           but in the cloud, we just clone this service to 'load balance'.`

NOTES:  A cool little demo in this area would be to add Pitch and Yaw as user defined columns in a spreadsheet and see if we can (real-time?) demonstrate the rocket moving through space.           