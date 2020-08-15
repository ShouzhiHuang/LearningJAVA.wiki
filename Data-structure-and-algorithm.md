# Problem Categories
[[Array|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#Array]]

## Array
[[Number of Good Pairs|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#number-of-good-pairs]]

[[Jewels and Stones|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#jewels-and-stones]]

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

### Jewels and Stones

You're given strings J representing the types of stones that are jewels, and S representing the stones you have.  Each character in S is a type of stone you have.  You want to know how many of the stones you have are also jewels.

The letters in J are guaranteed distinct, and all characters in J and S are letters. Letters are case sensitive, so "a" is considered a different type of stone from "A".

```
    public int numJewelsInStones(String J, String S) {
        //since 'J', 'S' will only contained character so we can intiate a int array with size 128
        int [] count = new int[128];
        char [] arrayJ = J.toCharArray();
        char [] arrayS = S.toCharArray();
        int ans = 0;
        for(char c: arrayS){
            count[c]++;
        }
        for(char c: arrayJ){
            ans += count[c];
        }
        return ans;
    }
```