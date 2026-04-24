

&#x20;                                      Python programs unit 1.







###### **>>>1a.py  Program: Reading and Displaying User Input**

###### **# Program: Input and Output**



name = input("Enter your name: ")

age = int(input("Enter your age: "))



print("Hello", name)

print("You are", age, "years old")



**Sample Output:**

Enter your name: Priya

Enter your age: 25

Hello Priya

You are 25 years old





###### **>>>1b.py Program: Reading and Displaying User Input**

###### **# Program: Input and Output**



name = input("Enter your name: ")

age = int(input("Enter your age: "))



print("Hello", name)

print("You are", age, "years old")   



**sample output :**

enter your name: Mounika                       

enter your age : 18

Hello Mounika

You are 18 years old



###### **>>> 1c.py program: Arithmetic operations**

###### **#program:Arithmetic operations**



a=int(input("enter first number:"))

b=int(input("enter second number:"))

print('sum:',a+b)

print('subtraction: ',a-b)

print('multiplication:', a\*b)

print('division:', a/b)

print('floor division:', a//b)

print('modulo:',a%b)

print('power:', a\*\*b)



**Sample output:** enter first number:3

enter second number:2

sum: 5

subtraction: 1

multiplication: 6

division: 1.5

floor division: 1

modulo: 1

power: 9

###### 

###### **>>> 1d.py program: Relational and logical operations**

###### **#program: Relational and logical operations**



a=int(input("enter first number:"))

b=int(input("enter second number:"))

print((a>2) and(b>=6))

\#logical AND

print(True and True)#True

print(True and False)#False

\#logical OR

print(True or False)#True

\#logical NOT

print(not True)#False



sample output: enter first number:7

enter second number:8

True

True

False

True

False



###### 

###### **>>> 1e.py bitwise operator**



x=int(input("enter first number:"))

y=int(input("enter second number:"))

a1=x \& y #bitwise AND

a2=x|y #bitwise OR

a3=\~x #bitwise NOT

a4= x^y #bitwise XOR

a5= x>>2 #>> bitwise right shift

a6= x<<2 #<< bitwise left shift

print("bitwise AND=",a1)

print("bitwise OR=",a2)

print("bitwise NOT=",a3)

print("bitwise XOR=",a4)

print("bitwise right shift=",a5)

print("bitwise left shift=",a6)



sample output: enter first number:4

enter second number:9

bitwise AND= 0

bitwise OR= 13

bitwise NOT= -5

bitwise XOR= 13

bitwise right shift= 1

bitwise left shift= 16



###### **>>> 1f.py program: Assignment operators** 

###### **#program: Assignment operators**



x=10

print("initial value :",x)

x+=5 #x=x+5

print("after +=:",x).



x-=3#x=x-3

print("after-=:",x)



x\*=2#x=x\*2

print("after\*=:",x)



x/=4#x=x/4

print("after/=:",x)



x//=2#x=x//2 floor division

print("after//=:",x)



x%=3#modulus

print("after %=:",x)



sample output: 

initial value: 10

after +=: 15

after-=: 12

after\*=: 24

after/=: 6.0

after//=: 3.0

after %=: 0.0



###### **>>> 1g.py program: Membership operators**

###### **#program to check membership in a list**



numbers=\[10,20,30,40,50]

\#check if 20 is in the list

print("is 20 in list?",20 in numbers)

\#check if 60 is not in the list

print("is 60 is not in list?",60  not in numbers)



sample output:

is 20 in list? True

is 60 is not in list? True



###### **>>> 1h.py program:2 Membership operator**

###### **#program to check membership in a string**



text="python programming"

print("is 'p' in text?",'p' in text)

print("is 'java' in text?",'java' not in text)



sample output:

is 'p' in text? True

is 'java' in text? True



###### **>>> 1i.py program: Identity operators**

###### **#identify operator with integers**



a=10

b=10

print("a is b:",a is b)

print("a is not b:",a is not b)



sample output:

a is b: True

a is not b: False



###### **>>> 1j.py identity operators**

###### **#different list objects.**



x=\[1,2,3]

y=\[1,2,3]

print("x is y:",x is y)

print("x==y:",x==y)



sample output:

x is y: False

x==y: True



###### **>>> 3a.py program: check even or odd(if statement)**

###### **#program to check even or odd**



num=int(input("enter a number:"))

if num %2==0:

&#x20;print("even number")





sample output: 

enter a number:4

even number



###### 

###### **>>> 3b.py program: positive ,negative or zero  using (if-else)**



num=int(input("enter a number:"))

if num >=0:

&#x20;print("non negative number")

else:

&#x20;print("negative number")



sample output:

&#x20;enter a number:7

non negative number



###### **>>> 3c.py program: largest of three numbers (if-elif-else)**

###### **# program to find largest of three numbers**



a=int(input("enter first number:"))

b=int(input("enter second  number:"))

c=int(input("enter third number:"))



if a>b and a>c:

&#x20;   print("largest :",a)

elif b > c:

&#x20;   print("largest:",b)

else:

&#x20;   print("largest:",c)



sample output:

enter first number:3

enter second  number:20

enter third number:80

largest: 80



###### **>>>3d.py program: print 1 to 5 using while loop**

###### **#while loop example**



i=1

while i <=5:

&#x20;    print(i)

&#x20;    i+=1

sample output:

1

2

3

4

5



###### **>>>3e.py program: print 1 to 5 using for loop** 

###### **# for loop example**



for i in range(1,6):

print(i)



sample output:

1

2

3

4

5





###### 

###### **>>>3f.py Program: Sum of First N Numbers**

###### **# Sum of N numbers**

n = int(input("Enter value of n: "))

sum = 0

for i in range(1, n + 1):

&#x20;   sum += i

print("Sum =", sum)

Sample Output:

Enter value of n: 5

Sum = 15



###### **>>>3g.py Program: Multiplication Table**

###### **# Multiplication table**



num = int(input("Enter a number: "))



for i in range(1, 11):

&#x20;   print(num, "x", i, "=", num \* i)

&#x20;

Output:

Enter a number: 3

3 x 1 = 3

3 x 2 = 6

3 x 3 = 9

...

3 x 10 = 30



###### **>>> 3h.py Program: Count Digits in a Number**

###### **# Count digits**



num = int(input("Enter a number: "))

count = 0

while num != 0:

&#x20;   num = num // 10

&#x20;   count += 1

print("Number of digits:", count)



Output:

Enter a number: 12345

Number of digits: 5



###### **>>>3i.py Program: Factorial using Loop**

###### **# Factorial**

num = int(input("Enter a number: "))

fact = 1

for i in range(1, num + 1):

&#x20;   fact \*= i

print("Factorial =", fact)



Sample Output:

Enter a number: 5

Factorial = 120























