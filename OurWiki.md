_**# Important explnatations:**_
**Polynom.Root:** Root function finds by recursion the first X value of a function where it’s Y value is smaller than Epsilon. it will throw exception when the X values are both positive or negative.

**Polynom.Area:** Area function calculates the area between a function to axis x from x0 to x1. Epsilon divides the calculation to epsilon-size areas.

**Monom(String)** constructor: a method which creates a Monomial from an inputted string, It checks the validity of the string via regex and then uses the helper methods to parse the coefficient and the exponents.

**Polynom(String)** constructor: a method which creates a Polynomial from an inputted string,
It checks the validity of the string via regex, and then splits the String into substrings which represent Monomial and then calls the Monomial(String) constructor for each of them.

**Polynom.subtract**(Polynom_able) : A method for subtracting a Polynom_able type from a Polynom. It simply multiplies the Polynom by (-1) Monom and then adds each of the Monos of the Polynom returned.


**DrawFunctions**(Integers,Ranges): which sets the general Draw parameters and iterating over the collection.
Later on it calls the DrawFunction helper method which actually draws each of the functions with randomized color from the Colors array. (Assisted by getRGB helper function which gets the actual values of the color RGB parameters)

**DrawFunctions**(String json_file):
Gets GUI parameters from JSON file using Gson lib. Uses the SetFromJson helper setter method.

**initFromFile**(String file):
Gets function Strings from a txt file, converting those using FileInputStream and DataInputStream, splits the txt file into lines and using the LineChecker helper method for each of the Lines.

**saveToFile**(String file):
Writing all collection data (Using ToString method for each Function from the collection)
Using Files and Paths libs

