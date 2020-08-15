# Problem Categories
[[Array|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#Array]]

## Array
[[Number of Good Pairs|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#number-of-good-pairs]]


### Number of Good Pairs

Given an array of integers nums.

A pair (i,j) is called good if nums[i] == nums[j] and i < j.

Return the number of good pairs.

```
  public int numIdenticalPairs(int[] nums) {

        //with constraints we can use array index to find the identical pairs.
        int res = 0, count[] = new int[101];
        //for each value a in list count
        for (int a: nums) {
            res += count[a]++;
        }
        return res;
  }
```
