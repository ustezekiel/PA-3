Mutia_PA-3
PROBLEM 1: 
``` python
# Pandas-P1.py
import pandas as pd

# Load the car data from CSV file
cars = pd.read_csv('Cars_file.csv')

# Show first 5 rows
print("First five rows:")
print(cars.head())

# Show last 5 rows
print("\nLast five rows:")
print(cars.tail())
First five rows:
               Model   mpg  cyl   disp   hp  drat     wt   qsec  vs  am  gear  \
0          Mazda RX4  21.0    6  160.0  110  3.90  2.620  16.46   0   1     4   
1      Mazda RX4 Wag  21.0    6  160.0  110  3.90  2.875  17.02   0   1     4   
2         Datsun 710  22.8    4  108.0   93  3.85  2.320  18.61   1   1     4   
3     Hornet 4 Drive  21.4    6  258.0  110  3.08  3.215  19.44   1   0     3   
4  Hornet Sportabout  18.7    8  360.0  175  3.15  3.440  17.02   0   0     3   

   carb  
0     4  
1     4  
2     1  
3     1  
4     2  

Last five rows:
             Model   mpg  cyl   disp   hp  drat     wt  qsec  vs  am  gear  \
27    Lotus Europa  30.4    4   95.1  113  3.77  1.513  16.9   1   1     5   
28  Ford Pantera L  15.8    8  351.0  264  4.22  3.170  14.5   0   1     5   
29    Ferrari Dino  19.7    6  145.0  175  3.62  2.770  15.5   0   1     5   
30   Maserati Bora  15.0    8  301.0  335  3.54  3.570  14.6   0   1     5   
31      Volvo 142E  21.4    4  121.0  109  4.11  2.780  18.6   1   1     4   

    carb  
27     2  
28     4  
29     6  
30     8  
31     2
```
PROBLEM 2:

``` python
# Pandas-P2.py
import pandas as pd

# Load the car data
cars = pd.read_csv('Cars_file.csv')

# a. Show first 5 rows with odd columns
odd_columns = cars.iloc[:5, ::2]
print("First five rows with odd columns:")
print(odd_columns)

# b. Find Mazda RX4 model
mazda = cars[cars['Model'] == 'Mazda RX4']
print("\nMazda RX4 details:")
print(mazda)

# c. Find cylinders for Camaro Z28
camaro_cylinders = cars.loc[cars['Model'] == 'Camaro Z28', 'cyl'].values[0]
print(f"\nCamaro Z28 has {camaro_cylinders} cylinders")

# d. Find cylinders and gear for three car models
models = ['Mazda RX4 Wag', 'Ford Pantera L', 'Honda Civic']
selected_cars = cars[cars['Model'].isin(models)]
result = selected_cars[['Model', 'cyl', 'gear']]
print("\nCylinders and gear for selected models:")
print(result)
First five rows with odd columns:
               Model  cyl   hp     wt  vs  gear
0          Mazda RX4    6  110  2.620   0     4
1      Mazda RX4 Wag    6  110  2.875   0     4
2         Datsun 710    4   93  2.320   1     4
3     Hornet 4 Drive    6  110  3.215   1     3
4  Hornet Sportabout    8  175  3.440   0     3

Mazda RX4 details:
       Model   mpg  cyl   disp   hp  drat    wt   qsec  vs  am  gear  carb
0  Mazda RX4  21.0    6  160.0  110   3.9  2.62  16.46   0   1     4     4

Camaro Z28 has 8 cylinders

Cylinders and gear for selected models:
             Model  cyl  gear
1    Mazda RX4 Wag    6     4
18     Honda Civic    4     4
28  Ford Pantera L    8     5
```
Coded by: Ert Ezekiel Mutia
