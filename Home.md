# Dgg sort - Pseudocode

```
// initial values must be: n=length(arr); pos1=0; pos2=n-1;
dgg_sort(arr, n, pos1, pos2):
    if n is even:
        if n == 2:
            if arr[pos1] > arr[pos1+1]:
                swap(arr[pos1], arr[pos1+1]);
            return;

        // compare arr[pos1] with arr[pos2], arr[pos1+1] with arr[pos2-1] and so on, and replace if the first is higher than the second
        rainbow_even();

        // recursive call on the first half numbers of the array (left)
        dgg_sort();

        // recursive call on the second half numbers of the array (right)
        dgg_sort();

        // compare values on the middle of the array using rainbow even method (size of the array = 1/4 of the original)
        rainbow_even();

        if n > 4:
            if n > 6:
                // recursive call on the first half numbers of the array, except for the first two (left)
                dgg_sort();

                // recursive call on the second half numbers of the array, except for the last two (right)
                dgg_sort();

            // check if the second element is higher than the third element
            if arr[pos1+1] > arr[pos1+2]:
                swap(arr[pos1+1], arr[pos1+2]);

            // check if the antepenultimate element is higher than the penultimate element
            if arr[pos2-2] > arr[pos2-1]:
                swap(arr[pos2-2], arr[pos2-1]);

    // n is odd
    else:

        if n == 3:
            // sort 3 elements in a otimized way
            return;

        // compare arr[pos1] with arr[pos2], arr[pos1+1] with arr[pos2-1] and so on, and replace if the first is higher than the second; the number in the middle is not compared
        rainbow_odd();

        // recursive call on the first half numbers of the array (left)
        dgg_sort();

        // recursive call on the second half numbers of the array (right)
        dgg_sort();

        // compare values on the middle of the array using rainbow odd method (size of the array = 1/4 of the original); the number in the middle is not compared
        rainbow_odd();

        if n > 5:
            if n > 7:

                // recursive call on the first half numbers of the array, except for the first two (left)
                dgg_sort();

                // recursive call on the second half numbers of the array, except for the last two (right)
                dgg_sort();

            // check if the second element is higher than the third element
            if arr[pos1+1] > arr[pos1+2]:
                swap(arr[pos1+1], arr[pos1+2]);

            // check if the antepenultimate element is higher than the penultimate element
            if arr[pos2-2] > arr[pos2-1]:
                swap(arr[pos2-2], arr[pos2-1]);

        // check if the value in middle is less than the value in his left
        if arr[pos1+n/2-2] > arr[pos1+n/2-1]:
            -> bubble middle value to left;
        else if arr[pos1+n/2-1] > arr[pos1+n/2]:
            -> bubble middle value to right;
   
    return;
```

# Quick bubble sort - Pseudocode

```

```
