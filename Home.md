# Pseudocode


```
dgg_sort(arr, n=length(arr), pos1=0, pos2=n-1):
    if n is even:
        if n == 2:
            if arr[0] > arr[1]:
                swap(arr[0], arr[1]);
            return;

        rainbow_even(arr, pos1, pos2); // compare arr[0] with arr[n-1], arr[1] with arr[n-2] and so on

    else:
```
