# LikertMakeR wiki!

## Purpose

LikertMakeR is available on CRAN. This GitHub repository is for updates that have not yet been published.

## updates

### March 2025

Now in Version 1.0.0

most functions completed.

#### Next Steps

 - a function for generating data from Repeated-measures ANOVA summary statistics

 - speeding up things

 - a blog post documenting the package and key functions

 

### February 2024

I added a new function, **_lcor_C()_**, which is an implementation of _lcor()_ written in **C++**. 

**_lcor_C()_** runs more than 100 times faster than _lcor()_. 

I intend to replace the current _lcor()_ with this function in the next **CRAN** submission.

#### Next steps

I'm making progress on:

- a faster version of the function _lexact()_, which produces a vector of Likert-scale values with exact first and second moments.

- a more precise version of _lfast()_ in which I iterate the scaled Beta sampling process, looking for a vector with better first and second moments.

- a new function, provisionally called "**_make_items()_**", which generates rating-scale items, based on a prespecified correlation matrix or a prespecified **Cronbach's _Alpha_**. 


