**_This page will obtain all the problems which I think have some classic technics in the solution._**

# Problem Categories
[[Array|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#array]]

[[Linked List|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#linked-list]]

[[Math|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#math]]

[[Binary Tree|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#binary-tree]]

[[Two Pointer|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#two-pointer]]

[[Recursion|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#recursion]]

***

## Array
[[Number of Good Pairs|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#number-of-good-pairs]]

[[Jewels and Stones|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#jewels-and-stones]]

[[How Many Numbers Are Smaller Than the Current Number|https://github.com/ShouzhiHuang/LearningJAVA/wiki/data-structure-and-algorithm#how-many-numbers-are-smaller-than-the-current-number]]

[[Move Zero|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#move-zero]]

## Linked List
[[Middle of the Linked List|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#middle-of-the-linked-list]]

## Math
[[Single Number|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#single-number]]
[[Happy Number|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#happy-number]]

## Binary Tree
[[Diameter of Binary Tree|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#diameter-of-binary-tree]]

[[Construct Binary Tree from Preorder and Inorder Traversal|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#Construct-binary-tree-from-preorder-and-inorder-traversal]]

## Two Pointer
[[Backspace String Compare|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#backspace-string-compare]]

## Recursion
[[Largest Time for Given Digits|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#largest-time-for-given-digits]]

***


### Number of Good Pairs
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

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
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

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

### How Many Numbers Are Smaller Than the Current Number
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Given the array nums, for each nums[i] find out how many numbers in the array are smaller than it. That is, for each nums[i] you have to count the number of valid j's such that j != i and nums[j] < nums[i].

Return the answer in an array.

```
    public int[] smallerNumbersThanCurrent(int[] nums) {
        //since the containts is 0<=nums[i]<=100 so we can use a int array to do sorting 
        int [] dict = new int[101];
        //first loop do sorting
        for(int i : nums) {
            dict[i]++;
        }
        //second loop calculate how many elements less than current element
        for(int i = 1; i < dict.length; i++) {
            dict[i] += dict[i-1];
        }
        
        for(int i = 0; i < nums.length; i++) {
            //to avoid additional comparation we can intiate dict size to 102.
            if(nums[i] == 0){
                nums[i] = 0;
            }
            else{
                nums[i] = dict[nums[i] - 1];
            }
        }
        return nums;
    }
```

### Middle of the Linked List
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Given a non-empty, singly linked list with head node head, return a middle node of linked list.

If there are two middle nodes, return the second middle node.

```
    public ListNode middleNode(ListNode head) {
        //get rid of conner case.
        if(head.next == null) return head;
        
        //to avoid unnecessary code add dummy head to the linked list.
        ListNode dummyHead = new ListNode(-1, head);
        //two pointers
        ListNode ptr1 = dummyHead;
        ListNode ptr2 = dummyHead;
        
        ListNode tmpPtr = null;
        while(ptr2 != null) {
            ptr1 = ptr1.next;
            ptr2 = ptr2.next;
            
            if(ptr2 == null) break;
            ptr2 = ptr2.next;
        }
        
        return ptr1;
    }
```

### Single Number
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Given a non-empty array of integers, every element appears twice except for one. Find that single one.

Note:

Your algorithm should have a linear runtime complexity. Could you implement it without using extra memory?

```
    public int singleNumber(int[] nums) {
        int ans = 0;
        for(int i: nums) {
            //XOR
            ans ^= i;
        }
        return ans;
    }
```

### Move Zero
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Given an array nums, write a function to move all 0's to the end of it while maintaining the relative order of the non-zero elements.

```
    public void moveZeroes(int[] nums) {
        int index = 0;
        for(int i: nums){
            if(i != 0) nums[index++] = i;
        }
        if(index < nums.length){
            for(int i = index; i < nums.length; i++){
                nums[i] = 0;
            }
        }
    }
```

### Happy Number
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Write an algorithm to determine if a number n is "happy".

A happy number is a number defined by the following process: Starting with any positive integer, replace the number by the sum of the squares of its digits, and repeat the process until the number equals 1 (where it will stay), or it loops endlessly in a cycle which does not include 1. Those numbers for which this process ends in 1 are happy numbers.

Return True if n is a happy number, and False if not.

```
    public boolean isHappy(int n) {
        if(n == 1) return true;
        
        int fast = n, slow = n;
        
        do{
            slow = getSum(slow);
            fast = getSum(getSum(fast));
        }while(fast != slow);
        
        //if it's a happy number then the fast will be waiting at 1 
        //if it's not happy then there is a loop so the slow and fast will not meet at 1
        //there have some graph concept
        return slow == 1 ? true : false;
    }
    
    public int getSum(int n) {
        int sum = 0, num = 0;
        while(n > 0) {
            num = n % 10;
            sum += num*num;
            n = n/10;
        }
        return sum;
    }
```

### Diameter of Binary Tree
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Given a binary tree, you need to compute the length of the diameter of the tree. The diameter of a binary tree is the length of the longest path between any two nodes in a tree. This path may or may not pass through the root.

```
    int maxDiameter;
    
    public int diameterOfBinaryTree(TreeNode root) {
        getDepth(root);
        return maxDiameter;
    }
    
    int getDepth(TreeNode node) {
        if(node == null) return 0;
        int rightDepth = getDepth(node.right);
        int leftDepth = getDepth(node.left);
        int tempDiameter = rightDepth + leftDepth;
        
        maxDiameter = maxDiameter < tempDiameter ? tempDiameter : maxDiameter;
        
        return 1 + (rightDepth > leftDepth ? rightDepth : leftDepth);
    }
```

### Backspace String Compare
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Given two strings S and T, return if they are equal when both are typed into empty text editors. # means a backspace character.
Note that after backspacing an empty text, the text will continue empty.
Example:
```
    Input: S = "a##c", T = "#a#c"
    Output: true
    Explanation: Both S and T become "c".
```

```
    //O(n) time complexity O(1) space complexity solution. 
    //We can also use stack to solve it but the space complexity will be O(n).
    public boolean backspaceCompare(String S, String T) {
        int indexS = S.length() - 1;
        int indexT = T.length() - 1;
        
        do{
            indexS = updateIndex(S, indexS);
            indexT = updateIndex(T, indexT);
            if(indexS < 0 || indexT < 0) break;
            if(S.charAt(indexS) != T.charAt(indexT)) return false;
            indexS--; indexT--;
        }while(indexS > -1 && indexT > -1);
        
        if(indexS < 0) return updateIndex(T,indexT) == -1;
        
        if(indexT < 0) return updateIndex(S,indexS) == -1;
        
        return true;
    }
    
    private int updateIndex(String str, int index) {
        if(index < 0) return -1;
        int count = 0;
        while(index > -1){
            if(str.charAt(index) == '#') count++;
            else if(count > 0 && str.charAt(index) != '#') count--;
            else if(count == 0 && str.charAt(index) != '#') return index;
            index--;
        }
        return index;
    }
```

### Largest Time for Given Digits
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Given an array of 4 digits, return the largest 24 hour time that can be made.

The smallest 24 hour time is 00:00, and the largest is 23:59.  Starting from 00:00, a time is larger if more time has elapsed since midnight.

Return the answer as a string of length 5.  If no valid time can be made, return an empty string.

```
    private int maxTime = -1;
    
    public String largestTimeFromDigits(int[] A) {
        permutation(A, 0);
        if(maxTime == -1) return "";
        
        else return String.format("%02d:%02d", maxTime/60, maxTime%60);
    }
    private void permutation(int [] array, int k) {
        if(k == array.length - 1) {
            buildTime(array);
            return;
        }
        else {
            for(int i = k; i < array.length; i++) {
                swap(array, i, k);
                permutation(array, k+1);
                swap(array, i, k);
            }
        }
    }
    private void buildTime(int[] array){
        int hours = array[0]*10 + array[1];
        int mins = array[2]*10 + array[3];
        if(hours < 24 && mins < 60) { 
            maxTime = Math.max(maxTime, hours*60 + mins);
        }
    }
    private void swap(int[] array, int x, int y) {
        int temp = array[x];
        array[x] = array[y];
        array[y] = temp;
    }
```

### Construct Binary Tree from Preorder and Inorder Traversal
[[back to top|https://github.com/ShouzhiHuang/LearningJAVA/wiki/Data-structure-and-algorithm#problem-categories]]

Given preorder and inorder traversal of a tree, construct the binary tree.

Note:
You may assume that duplicates do not exist in the tree.

For example, given

preorder = [3,9,20,15,7]
inorder = [9,3,15,20,7]
Return the following binary tree:
```
    3
   / \
  9  20
    /  \
   15   7
```

```
    HashMap<Integer,Integer> inorderIndexMap = new HashMap<>();
    int preorderIndex = 0;
    
    public TreeNode buildTree(int[] preorder, int[] inorder) {
        for(int i = 0; i < inorder.length; i++) {
            inorderIndexMap.put(inorder[i],i);
        }
        
        return buildTreeHelper(0, inorder.length-1, preorder);
    }
    
    private TreeNode buildTreeHelper(int start, int end, int[] preorder) {
        
        if(start > end) return null;
        //build root node from first element of given preorder array
        TreeNode root = new TreeNode(preorder[preorderIndex]);
        int pivot = inorderIndexMap.get(preorder[preorderIndex]);
        
        preorderIndex ++;

        root.left = buildTreeHelper(start, pivot-1, preorder);
        
        root.right = buildTreeHelper(pivot+1, end, preorder);
        
        return root;
    } 
```