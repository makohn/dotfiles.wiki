## LLDB Debugging

Example:

```c++
struct Thing {
    int a, b;
};

int main() {
  Thing fish[] = { (1, 2), (3, 4) };
}
```

([Twitter](https://twitter.com/lunasorcery/status/1096795183746822145))

##### Compile:

`g++ ltest2.cpp -g -o ltest2`

##### Debug:

`lldb ./ltest2`

##### Set breakpoint:

`b 4`

##### Run:

`r`

##### Print variable:

`p fish`

