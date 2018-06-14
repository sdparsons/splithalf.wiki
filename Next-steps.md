Welcome to the splithalf wiki!

Here I want to record, mostly for myself, the things that I would like to implement in the script

** THE BIG TASK - documentation

* include checks for accuracy variables - to warn that it needs to be coded as 1 and 0
* test putting everything into fewer functions, e.g. with indextype = 'diff_score' or similar




* a shiny app for each function - ideally the same app for each one, but first look at getting DPsplithalf to work. at the moment the condition list is not working properly, it accepts as condition1, but not as "condition1" or with c(), i think because it takes the contents as a string, so I'll have to figure out how best to sort this out. I think that I need eval(parse(text = "c("","")" )) - that should hopefully work. 


