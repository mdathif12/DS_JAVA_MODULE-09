# Ex20 Sorting an Array using Merge Sort Algorithm

## Date: 23.10.26

## AIM:
To design a program that sorts a given array of integers in ascending order without using built-in sorting functions, achieving O(n log n) time complexity and minimal space usage.

## Algorithm
1. Start the program.
2. Define a method `mergeSort()` that divides the array into two halves recursively until single elements remain.
3. Define a method `merge()` that merges two sorted halves into a single sorted array.
4. In the `main()` method:
   - Initialize an array of integers.
   - Display the original (unsorted) array.
   - Call the `mergeSort()` method to sort the array.
   - Display the sorted array.
5. Stop the program.

## Program:

```java
/*
Program to sort a given array of integers in ascending order using the Merge Sort algorithm
Developed by: Mohamed Athif Rahuman J
Register Number: 212223220058
*/

import java.util.*;

public class Solution {
    private void merge(int[] arr, int left, int mid, int right) {
        int[] leftHalf = Arrays.copyOfRange(arr, left, mid + 1);
        int[] rightHalf = Arrays.copyOfRange(arr, mid + 1, right + 1);

        int i = 0, j = 0, k = left;
        while (i < leftHalf.length && j < rightHalf.length) {
            if (leftHalf[i] <= rightHalf[j]) {
                arr[k++] = leftHalf[i++];
            } else {
                arr[k++] = rightHalf[j++];
            }
        }
        while (i < leftHalf.length) {
            arr[k++] = leftHalf[i++];
        }
        while (j < rightHalf.length) {
            arr[k++] = rightHalf[j++];
        }
    }

    private void mergeSort(int[] arr, int left, int right) {
        if (left >= right) {
            return;
        }
        int mid = left + (right - left) / 2;
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        merge(arr, left, mid, right);
    }

    public int[] sortArray(int[] nums) {
        mergeSort(nums, 0, nums.length - 1);
        return nums;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Solution solution = new Solution();

        int n = sc.nextInt();
        int[] nums = new int[n];
        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }

        int[] sorted = solution.sortArray(nums);
        System.out.println("Sorted array:");
        System.out.println(Arrays.toString(sorted));

        sc.close();
    }
}
```

## Output:
<img width="561" height="182" alt="image" src="https://github.com/user-attachments/assets/8909207f-3220-4841-8649-20fd9285092e" />

## Result:
Thus, Java program has been successfully implemented and executed.
It sorts the given array of integers in ascending order using the Merge Sort algorithm with a time complexity of O(n log n) and minimal extra space.
