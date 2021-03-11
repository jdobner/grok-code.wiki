# Theorems
``` 
>>> n1 = 1234
>>> n2 = 5678
>>> m = 17


>>> (n1 + n2) % m == ((n1 % m) + n2) % m
True

>>> (n1 + n2) % m == ((n1 % m) + (n2 % m)) % m
True

>>> (n1 * n2) % m == ((n1 % m) * n2) % m
True

>>> (n1 * n2) % m == ((n1 % m) * (n2 % m)) % m
True

```
