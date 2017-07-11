### create_relax_files.py 
Script creates averaged seasonal profile for Si, NO3, PO4, O2, Alk,and pH from WOD 
1. read variable in a file (name is variable is input argument to function, you call it later) 
2. Cycle to remove stations where all the values are nan    
3. Transpose array
4. Delete columns ( used to be rows before trasnponation) containing only nans ( it does not affect 1d numdays array) 
5. Transpose back
6. Interpolate to standard horizonts ynew = np.arange(0,100, 1)
7. Function to select data by one month. 
8. Transpose and calculate mean for each standard horizont. call function to calculate means for each month
9. Now we have 1d array with mean, st. horizonts for 1 month.
10. write this array n times, n = number of days in this month. 
11. Transpose array, flatten it. 
12. For Alkalinity and Oxygen we convert units to micromoles/l
13. Create 2d array of numbers of days 
14. Plot means to check 
15. Create 2d array with depths,numbers of days, concentrations of variable and save it to txt file .
