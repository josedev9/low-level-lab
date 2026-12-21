-Werror=unused-parameter not the same as uninitialized variable, it means unused and populated by OS with garbage, need to remember
Two analyzers runned Undefined Behavior Sanitizer, for C syntax, and Address Sanitizer which focuses in addresses integrity, line 5 fails with an undefined behavior problem based on UBS output, cannot write onto unasigned memory addresses
