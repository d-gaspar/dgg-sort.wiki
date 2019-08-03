# Pseudocode


```
// initial values must be: n=length(arr); pos1=0; pos2=n-1;
dgg_sort(arr, n, pos1, pos2):
    if n is even:
        if n == 2:
            if arr[0] > arr[1]:
                swap(arr[0], arr[1]);
            return;

        // compare arr[0] with arr[n-1], arr[1] with arr[n-2] and so on, and replace if the first is higher than the second
        rainbow_even(arr, pos1, pos2);

        // recursive call on the first half numbers of the array (left)
        dgg_sort(arr, n/2, pos1, pos1+n/2-1);

        // recursive call on the second half numbers of the array (right)
        dgg_sort(arr, n/2, pos1+n/2, pos2);

    else:
```
