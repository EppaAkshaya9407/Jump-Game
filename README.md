# Jump-Game
nums = list(map(int,input("Enter Integers:").split()))
n = len(nums)
r = 0
for i in range(n):
    if i > r:
        print(False)
        break
    r = max(r, i + nums[i])
else:
    print(True)
