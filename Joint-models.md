## We should copy all this to somewhere else! OSPREE? Lab git?
_Thanks to Cat (backup of Deirdre) for backing this up elsewhere (maybe just wait until we finish this adding stuff to this page and/or when a new location becomes critical)?_

## Joint modeling resources/notes

[Discourse thread on me asking for resources](https://discourse.mc-stan.org/t/recommended-resources-on-what-i-keep-calling-a-joint-model/20032/4) -- Geoff/Cat read/skim MRI paper! Recommend looking at equation 9 to see the joint likelihood.

From emails: **Deirdre/Mira** will look into cuts and if they do or don't apply to us ....
* Gelman wrote, Hi, yes, this comes up in PK/PD models; see here: https://statmodeling.stat.columbia.edu/2020/01/08/how-to-cut-using-stan-if-you-must/
* Then Jonah replied:
> I'm not sure if you're in the same situation as the PK/PD models Andrew referenced. If you are then the issues related to "cut" from the post Andrew linked to are relevant, but there are also plenty of situations where it makes sense to do what you're describing without worrying about the issues related to "cut". I don't know enough about your application to say one way or the other, but if you don't have that concern then I would say it's clearly better to fit everything together in one big model like you were thinking. I can't think of any argument in favor of splitting it up if the PK/PD type concerns don't apply in your case (and they don't apply in many cases). 

Random thought ... how is what we want to different from how observation models are used in [state space models](https://statmodeling.stat.columbia.edu/2019/04/15/state-space-models-in-stan/)? ... maybe also measurement models? Check both! -- **Dan/Faith**

## Terminology
- 'Joint estimation' and `joint fitting' seem common... but still no reference.

## More info 
- We probably still need a good reference for joint estimation is best!

- Cuts! Do the analysis for PK model, take the parameter estimates from PK model and stick into PD model. Uncertainty is not carried! You just take the point estimates. ('Cut' is a term in BUGS, as explained on page 40 [here](https://www.mrc-bsu.cam.ac.uk/wp-content/uploads/manual14.pdf))

- For the discussion of people trying to implement Cuts in Stan, see these posts: [here ](https://groups.google.com/g/stan-users/c/ruxPAhBPI4A/m/Aj-BvWGOlEQJ) for someone trying to convert from BUGS, and [here ](https://groups.google.com/g/stan-users/c/LIPi6yKTykc/m/mbdSObrSOlQJ?pli=1) for someone who just wanted to learn more.

- [PK/PD models - Cuts in Bayesian graphical models](https://link.springer.com/article/10.1007/s11222-014-9503-z)
- Andrew Gelman's blog: [Don't get me started on 'cuts'](https://statmodeling.stat.columbia.edu/2016/02/20/dont-get-me-started-on-cut/)

- [BRMS measurement model](https://rdrr.io/cran/brms/man/me.html)

- [We're all doing state-space wrong in ecology (says UBC stats prof)](https://www.nature.com/articles/srep26677)
