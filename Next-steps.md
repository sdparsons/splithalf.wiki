Welcome to the splithalf wiki!

Here I want to record, mostly for myself, the things that I would like to implement in the script

* confidence intervals for the splithalf estimates, firstly just set to containing 95% of the estimates from the random procedure. I have put together a basic version of how this might work in splithalf(), but need to test its usability, at the moment it would just be the 2.5 and 97.5 percentiles - but this may also be useful. I will need to figure out how to explain this and write a paragraph or two about it.

* a shiny app for each function - ideally the same app for each one, but first look at getting DPsplithalf to work. at the moment the condition list is not working properly, it accepts as condition1, but not as "condition1" or with c(), i think because it takes the contents as a string, so I'll have to figure out how best to sort this out. I think that I need eval(parse(text = "c("","")" )) - that should hopefully work. 

* reliability for other tasks, eg. the attention network task - check this for julia

