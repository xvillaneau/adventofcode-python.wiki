# Advent of Code 2019, day 1

https://adventofcode.com/2019/day/1

This is the first puzzle of the 2019 edition of Advent of Code. As per tradition, it's a relatively simple puzzle that's accessible to new programmers in look for a challenge. So I will be going a little more into the details than usual on this one.

## Part 1

### The maths

The first part involves:

1. take an input number,
2. divide it by three,
3. round down the result,
4. subtract two from the result.

This can be done in Python with:

```python
>>> mass = 1969
>>> (mass // 3) - 2
654
```

The `//` operator here is the integral division, as opposed to `/` which is the floating-point division:

```python
>>> 3 // 2
1
>>> 3 / 2
1.5
```

We need to round down the result, so the integral division is ideal since it does that for us. Other programming languages may not have that feature built-in, in which case the common solution is to use a maths library. For example in JavaScript:

```js
fuel = Math.floor(mass / 3) - 2
```

**Extra note:** Integral division also rounds down the result when dealing a negative factor. While this doesn't apply here, you might want to keep this in mind.

### Reading the data

The second challenge for beginners here will be to read the puzzle input file. It is a plain-text list of 100 numbers with one number per line. Here's a working (and relatively safe) solution:

```python
numbers = []
with open("data_2019_day_01.txt") as data:  # Or however you called your file
    for line in data:  # Iterating over a file object yields its lines
        line = line.strip()  # Remove the trailing \n if present
        if line:  # Check that the line is not empty
            numbers.append(int(line))  # Convert the line into a number
```

There are ways to shorten the code above, but this implementation should safely handle cases where your list of numbers is terminated by one of more blank lines.

**Note:** The `int` constructor will safely ignore blank spaces around a number, but will raise an error if called on something that's not a number:

```python
>>> int("1234")
1234
>>> int("\t1234  \n")
1234
>>> int("")
ValueError: invalid literal for int() with base 10: ''
```

Alternatively, data science libraries like [Pandas](https://pandas.pydata.org/) have [built-in tools](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html) to read numeric data from files.

**Note:** I strongly recommend building your own library to read and parse simple files and keep it around for Advent of Code! Many puzzles will take this of input.

## Part 2

If you are new to Advent of Code, welcome to your first "part two"! This second half of the issue is always hidden until you solve (and submit your solution to) part one. Typically, part two introduces new details that take the problem a little further. If you're lucky, you might be able to re-use most of your code from part 1! If not, you might be in for a wild ride of re-factoring and optimization…

Here we are introduced to the harsh reality that fuel is heavy. Rockets (and planes) have to take extra fuel on board for the sole purpose of flying the fuel itself. The good news is that this extra fuel uses the same calculation as before, applied as many times as necessary until the result is zero or negative.

Here is an implementation using a loop:

```python
def total_fuel_required(mass):
    total_fuel = 0
    fuel = (mass // 3) - 2  # Fuel for flying the module mass
    while fuel > 0:  # Check if we're done
        total_fuel += fuel  # Add the current result to the total
        fuel = (fuel // 3) - 2  # Compute the fuel needed to fly that fuel
    return total_fuel
```

This function can then be applied to each line in the input to get the total fuel required.

## Example implementation

Here is a full Python implementation to solve this puzzle:

```python
def fuel_required(mass):
    return (mass // 3) - 2

def total_fuel_required(mass):
    total_fuel = 0
    fuel = fuel_required(mass)
    while fuel > 0:
        total_fuel += fuel
        fuel = fuel_required(fuel)
    return total_fuel

def read_input_data(filename):
    data = []
    with open(filename, "r") as data:
        for line in data:
            line = line.strip()
            if line:
                data.append(int(line))
    return data

def main(filename):
    data = read_input_data(filename)
    part_1 = sum(fuel_required(mass) for mass in data)
    print("Day 1, part 1:", part_1)
    part_2 = sum(total_fuel_required(mass) for mass in data)
    print("Day 1, part 2:", part_2)

if __name__ == "__main__":
    # Will only run if this file is executed directly
    main("aoc_2019_day_01_data.txt")
```