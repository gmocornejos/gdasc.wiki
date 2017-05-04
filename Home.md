# Introduction

GDASC stands for generic data structures in C programming language. It provides simple, thread-safe, data structures with the full type-cheking of ANSI C 1999 standard.

Currently, only vector and dictionary containers are implemented. 


### Pages

[General overview](https://github.com/gmocornejos/gdasc/wiki/General-overview)

[Vector container](https://github.com/gmocornejos/gdasc/wiki/Vector-container)

[Dictionary container](https://github.com/gmocornejos/gdasc/wiki/Dictionary-container)

[Thread-safeness](https://github.com/gmocornejos/gdasc/wiki/Thread-safeness)

### Quick start-up

First, you need to include the corresponding header:

    #include "../gdasc_vector.h"

In your header file, you must declare a new type of container, this will expand a new container class:

    // header.c
    #include "../gdasc_vector.h"
    
    VECTOR_DECLARE(int, vec_int)

The second argument in `VECTOR_DECLARE` is the class name, commonly naming vec_[type] is a good idea. This class has a **global scope**.

Somewhere in your code files (not header files!), you must generate the type-safe code for manipulating the container:

    VECTOR_GEN_CODE(int, vec_int)

Arguments of `VECTOR_DECLARE` and `VECTOR_GEN_CODE` must be the same. Now you can create a new container for `int`:

    // code.c
    #include <stdio.h>
    #include "header.c"

    VECTOR_GEN_CODE(int, vec_int)
    
    // this function compares two ints, it is necessary to find an element contained in vector. 
    int cmp_int(int a, int b){
        return a - b;
    }

    int main(int argc, char * argv[]){
        vec_int fibonacci = vec_int_class.constructor();
        fibonacci->append(fibonacci, 0);
        fibonacci->append(fibonacci, 1);
       
        for(int i = 2; i < 100, ++i)
            // Add elements at index i-1 and i-2, append result
            fibonacci->append(fibonacci, fibonacci->index(fibonacci, i-1, cmp_int) 
                                         + fibonacci->index(fibonacci, i-2, cmp_int));

        // Print all elements in fibonacci vector container
        for(vec_int_itr i = fibonacci->begin; i != fibonacci->end; ++i)
            printf("%d ", *i);
        printf("\n");
    }


