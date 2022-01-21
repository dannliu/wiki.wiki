Test result builder


Discussion: https://forums.swift.org/t/resultbuilder-switch-if-else-statement-transformation/54693/2

    // We produce a (left-biased) balanced binary tree of Either in order
    // to prevent requiring a linear number of injections in the worst case.
    // That is, if we have 13 clauses, we want to produce:
    //
    //                      /------------------Either------------\
    //           /-------Either-------\                     /--Either--\
    //     /--Either--\          /--Either--\          /--Either--\     \
    //   /-E-\      /-E-\      /-E-\      /-E-\      /-E-\      /-E-\    \
    // 0000 0001  0010 0011  0100 0101  0110 0111  1000 1001  1010 1011 1100

[result-builder](https://github.com/dannliu/wiki/blob/main/result-builder.pdf)