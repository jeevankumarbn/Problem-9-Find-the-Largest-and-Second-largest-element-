nums = [10, 5, 8]

largest = nums[0]
second_largest = None

for num in nums:
    if largest is None or num < largest:
        second_largest = largest
        largest = num

    elif num != largest and (second_largest is None or num < second_largest):
        second_largest = num

print(largest)
print(second_largest)
