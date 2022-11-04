#### A brief ordered non-syntactical description of how our program works at the main() function level.
***NOTE: For more granular information on a specific functionality, click the function name or navigate to that function's page in the sidebar.***

1. The program first checks to ensure the user input a filename for the configuration file as an argument for the program. If no filename is provided, the program exits with an error and prompts the user to try again with a filename as an argument.

2. [fileIO()](./fileIO): The fileIO function reads in the configuration file first to identify the name of the region file, the refresh rate, and the maximum time the simulation should run for. Then, the information is stored in the appropriate data members of the Map struct as zone or zone descendant object or integer data. 

3. //TODO