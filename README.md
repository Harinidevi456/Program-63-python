sum = 0
number = int(input(&quot;Enter an integer: &quot;))
while(number!=0):
digit = number%10

sum = sum+digit
number = number//10
print(&quot;Sum of digits is: &quot;, sum)
output
Enter an integer: 905
Sum of digits is: 14
