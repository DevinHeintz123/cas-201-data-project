I'm leaving comments here because you submitted incorrectly. 

You should have used the template repo (instead of forking the repo itself). Beyond that you needed to open a PR from a branch in this repo into the `main` branch on your local repo.

Here's the comments: 

Your answers are partly correct for the Milestone. +12/15 points.
You got the right number of counties (3,111), and your median shift (1.55) isvery close (off by ~0.02). But several of your county shifts are off, and so is part of your top-10 lists. 
I'm pretty sure this is because of how you combined rows: in some states, each county has a TOTAL row plus separate rows for each voting mode (Election Day, Absentee, Early Voting). This has an unobvious effect that summing those row counts everything twice. 
Summing all of them counts votes twice. Look at Mahaska, IA, your #1 county toward D: in 2024 its Election Day row has more Democratic votes than its TOTAL row. That's a sign the rows can't added up this way. Instead within each county, year and party, use the TOTAL row if there is one, otherwise sum the mode rows. 

Also, your results.json was never filled in. Please complete it and run check_results.py before the final part.


Your validation found 2,795 missing mode values and 83 duplicate rows. That was the right check, but those findings might have suggested the the double-counting problem. Follow up on those checks. +2/3 for exploring the data.


Your histogram is clear and labeled. Good job. +2/2


Your explanation of the Kansas City and Oglala Lakota mismatches is good but it doesn't explain why some counties have several rows per candidate, so think about that for the final. +1/2


The code uses inline comments to explain your logic. +3/3.


Grade: 20/25 for the Milestone.
