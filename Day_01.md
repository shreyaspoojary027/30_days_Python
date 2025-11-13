# 1st_Day_Challenge

### Q1.Given a list of numbers, find the sum of even numbers only.
### nums = [12, 15, 18, 21, 24, 27]
```Python
nums = [12, 15, 18, 21, 24, 27]

total = 0
for i in nums:
    if i%2 ==0:
        total = total+i
    else:
        continue
print('Sum of a number: ',total)
```
