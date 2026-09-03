# ECE 2112 - EXPERIMENT 2: NUMERICAL PYTHON (NUMPY)

HUIT, THIMOTY JOSHUA O.

2ECE-B

2/9/2026

## Objective of this Activity

The objective of this activity is to develop skills in using **NUMPY**. This activity aims us to develop the ability to create, reshape and normalize the multidimensional arrays, apply the vectorized operations without using the standard loops, and use Boolean indexing to filter elements based on their specific conditions.

## A. REPRODUCIBLE NORMALIZATION PROBLEM

This Code:

    np.random.seed(2112)
    X = np.random.randint(10, 101, size=(5, 5))

This code creates a reproducible random 5x5 NUMPY array named X containing integers that are from 10 to 100

The first line, np.random.seed(2112), sets a random seed so that the same random values will be generated every time the code is executed. This makes the result reproducible.

Then for the second line, X = np.random.randint(10, 101, size=(5, 5)), generates random integers from 10 to 100 and arranges them into a 5 x 5 array. The value 101 is used because the upper limit of np.random.randint() is not included

### Normalization Code:

    X_mean = X.mean()
    X_std = X.std()

    X_normalized = (X - X_mean) / X_std

This code calculates the mean and standard deviation of the 25 elements inside the array.

The X.mean() calculates the mean of all the mean of all the elements in X, while X.std() calculates the standard deviation

The array is then normalized using the formula:

    Z = (X - mean) / standard deviation 

The code (X - mean) subtracts the mean from every element in the array, while dividing by X_std scales the values based on the standard deviation.

After normalization, the mean of X_normalized should be approximately 0, while its standard deviation should be approximately 1. Small differences may occur because of floating-point rounding.

## B. CUBES DIVISIBLE BY 4 PROBLEM

This Code:

    C = (np.arange(1, 101) ** 3).reshape(10,10)

This code creates the first 100 positive integers using np.arange(1, 101).

The ** 3 operation cubes every element in array. For example:

    1**3 = 1
    2**3 = 8
    3**3 = 27

After cubing all 100 numbers the .reshape(10, 10) changes the arrangement of the values into a 10 x 10 NumPy array named C.

This means that the array contains the cubes of the numbers from 1 to 100 in row-major order.

### Boolean Filtering

    div_by_4 = C[C % 4 == 0]

This code uses Boolean indexing to select values in C that are divisible by 4.

The C % 4 calculates the remainder when each element is divided by 4.

For the condition C % 4 == 0, checks which values have a remainder of 0. If the remainder is 0, then that value is divisible by 4.

The selected values are then stored in div_by_4

## C. ABOVE-MEAN SQUARES PROBLEM

This Code:

    S = (np.arange(1, 37) ** 2).reshape(6, 6)

This code creates the first 36 positive integers using np.arange (1, 37).

The ** 2 operation squares every element:

    1**2 = 1
    2**2 = 4
    3**2 = 9

After squaring all 36 numbers, the .reshape(6, 6) changes the array into a 6 x 6 NumPy array named S.

The values are arranged in increasing row-major order as required by the problem.

Also,

    S_mean = S.mean()

This code calculates the mean of all the elements in S and stores the result in S_mean.

### Boolean Filtering

    above_mean = S[S > S_mean]

This code uses Boolean indexing to select only the elements that are strictly greater than the mean. Also, the condition S > mean, checks every elements in S. If an element is greater than the mean, it is selected and stored in above_mean. If an element is equal to or less than the mean, it is not selected.

The required result should contain 15 elements, with the first selected value being 484 and the last selected value being 1296.


## Conclusion

This experiment shows how NumPy can be used to perform different numerical operations on multidimensional arrays. The three problems demonstrate how to create and reshape arrays, perform vectorized mathematical operations, calculate statistic such as the mean and standard deviation, and use Boolean indexing to filter specific elements.

