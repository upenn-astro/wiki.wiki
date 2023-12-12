

Use these modules

```
module load NiaEnv/2022a                                                                                        
module load autotools                                                                                           
module load gcc/11.3.0                                                                                          
module load openblas                                                                                            
module load gsl                                                                                                 
module load openmpi                                                                                             
module load fftw                                                                                                
module load python
```

Then update
`python -m pip install cython numpy -I`

Install ducc0 and mpi4py from pip without binaries:
`pip install <package> --no-binary <package> -vvv --no-cache-dir`


and then edit the __init__.py file in your mpi4py installation as described here:
https://docs.scinet.utoronto.ca/index.php/Python#Error_messages

Finally, install pixell by cloning the repo and building in place.