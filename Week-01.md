### CodingBat Java

CodingBat is in my opinion the most valuable resource 

### Compilation

Hopefully you have heard the word 'compile' or 'compiling' when it comes to computer programming. 
It is the process where your (mostly) English code is translated to a machine language that looks
more like

```
_move_if_noexcept_iteratorIiSt13move_iteratorIPiEET0_PT__ZNSt16allocator_traitsISaISt6vectorIiSaIiEEEE7destroyIS2_EEvRS3_PT__ZSt19__relocate_object_aISt6vectorIiSaIiEES2_SaIS2_EEvPT_PT0_RT1__ZSt4copyISt13move_iteratorIPiES1_ET0_T_S4_S3__ZNSt6vectorIiSaIiEE11_S_relocateEPiS2_S2_RS0__ZNSt12_Vector_baseIiSaIiEE12_Vector_implC1ERKS0__ZNSt12_Vector_baseISt6vectorIiSaIiEESaIS2_EEC2Ev_ZNSt16allocator_traitsISaISt6vectorIiSaIiEEEE9constructIS2_JRKS2_EEEvRS3_PT_DpOT0__ZSt7forwardIRKSt6vectorIiSaIiEEEOT_RNSt16remove_referenceIS5_E4typeE_ZSt12__relocate_aIPSt6vectorIiSaIiEES3_SaIS2_EET0_T_S6_S5_RT1___cxa_atexit@@GLIBC_2.2.5_ZSt8_DestroyIPSt6vectorIiSaIiEEEvT_S4__ZNSt12_Vector_baseIiSaIiEE12_Vector_implC2EOS2__ZN9__gnu_cxx13new_allocatorISt6vectorIiSaIiEEE9constructIS3_JS3_EEEvPT_DpOT0__ZdlPv@@GLIBCXX_3.4_ZNSt6vectorIS_IiSaIiEESaIS1_EE14_S_do_relocateEPS1_S4_S4_RS2_St17integr
```

### Variables

In COMP1000, one of the first thing you were taught is variables, because I imagine you can't
do much programming without having variables. You were taught that variables have *types*, 
for example, to declare an integer, you can write
```
int i = 5;
```
Here `i` is the variable name, `int` is the type, and we assign it the value 5. Easy stuff, right?
Well, let's try to do the things that they tell you not to do. If I just write
```
int i;
```
what is the value of `i`? If I just print it out, what happens?

Eclipse is nice enough to let you know if you try to use a variable 
Java is nice enough to assign the value 0 when you declare an integer (or 0.0 for a float), but this is 
not something you can assume in other languages. 




