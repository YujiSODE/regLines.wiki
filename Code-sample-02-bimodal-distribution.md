# sample codes to fit bimodal distribution
## Using interval of 0.3
    #bimodal02_sample_regLines.tcl
    #test codes for "regLines.tcl"
    source ./regLines.tcl;
    #bimodal data
    set x {0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.0 1.1 1.2 1.3 1.4 2.5 2.6 2.7 2.8 2.9 3.0 3.1 3.2};
    set y {2 4 8 12 9 16 18 24 28 23 15 10 8 4 0 3 5 8 10 7 14 8 4};
    #input data range: 0.3
    ::regLines::reglines $x $y "reglinesSample[clock seconds]";

![1520603057_bmddist](https://user-images.githubusercontent.com/19919184/37962913-ac3b448e-31f7-11e8-943c-c600774673de.png)  
output script is [here](https://gist.github.com/YujiSODE/fd0b6164461cbd5df862c11cb38f2fcf)  
### Generated random variables using interval of 0.3
![1520604859datafreq](https://user-images.githubusercontent.com/19919184/37212169-9ee57fca-23f1-11e8-82f5-8f9cd417cba3.png)  
## Using manual interval
    #bimodal_sample_regLines.tcl
    #test codes for "regLines.tcl"
    source ./regLines.tcl;
    #bimodal data
    set x {0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.0 1.1 1.2 1.3 1.4 2.5 2.6 2.7 2.8 2.9 3.0 3.1 3.2};
    set y {2 4 8 12 9 16 18 24 28 23 15 10 8 4 0 3 5 8 10 7 14 8 4};
    #input data range: 0.0 0.2 0.4 0.6 0.8 1.0 1.2 1.4 2.5 2.7 2.9 3.1 3.2
    ::regLines::reglines $x $y "reglinesSample[clock seconds]";

![1520317514_bmddist](https://user-images.githubusercontent.com/19919184/37019029-fb8a484a-2159-11e8-99ba-47233f20500c.png)  
output script is [here](https://gist.github.com/YujiSODE/b83fcbf07b806070d285587903de932b)  
### Generated random variables using manual interval
![1520318955datafreq](https://user-images.githubusercontent.com/19919184/37019114-5be54820-215a-11e8-8dee-5d88a566187b.png)