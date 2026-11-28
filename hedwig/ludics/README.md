# Algorithms for Game Development (R1UC546B)

### Q: Write a `Lua` program to calculate Simple-Interest.
```
print("Enter Principal Amount:")
P = tonumber(io.read())

print("Enter Rate of Interest:")
R = tonumber(io.read())

print("Enter Time (in years):")
T = tonumber(io.read())

SI = (P * R * T) / 100

print("Simple Interest =", SI)
```

Output:
```
Enter Principal Amount: 100
Enter Rate of Interest: 12
Enter Time (in years): 10
Simple Interest = 120
```

### Q: Build a basic calculator that performs `addition`, `subtraction`, `multiplication`, and `division`.
```
function mathematica(x, y, operator)
	if operator == "+" then
		return x+y

	elseif operator == "-" then
		return x-y

	elseif operator == "*" then
		return x*y

	elseif operator == "/" then
		if y ~= 0 then
			return x/y
		else
			return
		end
	end

	return nil
end

repeat
	io.write("X: "); local x = tonumber(io.read())
	io.write("Y: "); local y = tonumber(io.read())
	io.write("Operator: "); local operator = io.read()
	print(string.format("%g\t%g\t%g\n", x, y, mathematica(x, y, operator)))

	io.write("Continue? (0/1)\n::> ")
	checkForLoop = tonumber(io.read())
until checkForLoop == 0
```

Output:
```
X: 10
Y: 20
Operator: *
10	20	200

Continue? (0/1)
::> 0
```

### Q: Write a `Lua` program to calculate the `factorial` of a given number.
```
function fibonacci(x)
    local firstTerm, secondTerm = 0, 1
    local nextTerm = firstTerm + secondTerm

    io.write(string.format("Fibonacci Series: %d, %d, ", firstTerm, secondTerm))
    for i = 3, x do
        io.write(string.format("%d, ", nextTerm))

        firstTerm = secondTerm
        secondTerm = nextTerm
        nextTerm = firstTerm + secondTerm
    end
    io.write("\n")
end

print("Fibonacci Series -- till what term?")
local foo = tonumber(io.read())
fibonacci(foo)
```
Output:
```
Fibonacci Series -- till what term?
10
Fibonacci Series: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34,
```

### Q: Develop a program that determines whether a given number is prime or not.
```
function factorial(x)
    if x == 1 then
        return x
    end
    
    return x * factorial(x-1)
end

print("Factorial -- Number?")
local bar = tonumber(io.read())
io.write(string.format("Factorial(%d): %d\n", bar, factorial(bar)))
```

Output:
```
Factorial -- Number?
10
Factorial(10): 3628800
```

### Q: Write a Lua program to generate the Fibonacci sequence up to a specified number.
```
function checkPrime(x)
    if x <= 1 then
        return false
    end

    if x == 2 then
        return true
    end
    
    for i = 2, x-1 do
        if x % i == 0 then
            return false
        end
    end
    
    return true
end

print("CheckForPrime -- Number?")
local qux = tonumber(io.read())
io.write(string.format("CheckForPrime(%d): %s\n", qux, tostring(checkPrime(qux))))
```

Output:
```
CheckForPrime -- Number?
10
CheckForPrime(10): false
```

### Q: Develop a game where the computer generates a random number, and the user has to guess it and the user plays against the computer.
```
math.randomseed(os.time())
secret = math.random(100)

print("Guess a Number?\n(Between 1 to 100)")
local counterForInput = 0

repeat
    hogeri = tonumber(io.read())
    counterForInput = counterForInput + 1
    computerRand = math.random(100)

    if hogeri < secret then
        io.write("Too Low! Try Again..\n")
    elseif hogeri > secret then
        io.write("Too High! Try Again..\n")
    else
        io.write("🎉 Congratulations! You guessed the correct number!\n")
        break
    end
    
    io.write(string.format("\nComputer thinking.. \n%d\n", computerRand))
    if computerRand < secret then
        io.write("Too Low! Try Again..\n")
    elseif computerRand > secret then
        io.write("Too High! Try Again..\n")
    else
        io.write("🎉 Sucker! You lost to a Computer.\n")
        break
    end

until hogeri == secret or computerRand == secret

io.write(string.format("\nSucker you took %d attempts!\n", counterForInput))
```

Output:
```
Guess a Number?
(Between 1 to 100)
50
Too Low! Try Again..

Computer thinking.. 
56
Too Low! Try Again..

60
Too Low! Try Again..

Computer thinking.. 
64
🎉 Sucker! You lost to a Computer.

Sucker you took 5 attempts!
```
