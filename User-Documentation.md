This project is intended to help someone explore what it might take to get to their Dream Job, hence it is named the Dream Job Skill Guide. 

The user should start by running the `start_here.py` script in Terminal. It takes about a minute to run, then you will be prompted with a yes/no question: Do you know your Dream Job? 

From here on, the script will route you through 2 different options based on your response:


**Option A (yes):**
If you typed 'yes' to the prompt, you will be asked to enter your current job title and your dream job title. 

There are 879 unique titles available for selection in our data. If your title leads to an invalid error, please navigate to the dataset folder on Github via: https://github.com/NoViceBringa/CAS502-Dream-Job-Skill-Guide --> data --> Skills.xlsx. Download the raw .xlsx file and browse the full list of available titles in the Title column. Pick the ones closest to either your current title or your dream job title (the Titles data is the same for both). 

When both titles are valid, the program will show you the Top 5 Skills that you will need to help you land your dream job. 


**Option B (no):**
If you typed 'no' to the prompt, you will be asked to enter your current job title. 

Similar to Option A, if your input leads to an invalid response error, please navigate to the dataset folder on Github via: https://github.com/NoViceBringa/CAS502-Dream-Job-Skill-Guide --> data --> Skills.xlsx. Download the raw .xlsx file and browse the full list of available titles in the Title column. Pick the ones closest to either your current title and enter that instead. 

The program will then show you the Top 5 jobs that you can aim for, based on how much overlap your current skills have with skills needed in that job. 


_____

**Skills exploration**

There is also a script from the original project that this project forked from. The `skills.py` script is intended for skills exploration, and it will show you which skills are most often used together with a certain skill, and some jobs in which both skills are used. 

To run this, run `skills.py` in your Terminal. It will ask for a skill ID input, which is basically the "Element ID" in the the Skills.xlsx file mentioned above. Use Skills.xlsx to browse the list of Skills (Element Name) and Skills ID (Element ID).

The program will then print the first 10 skills most often used with the entered skill and 5 job types in which both skills are used. 

-----

Other scripts in the repository for reference:
- usera_feature_v1.py: This is the underlying script for the User A (yes / know dream job) path. 
- userb_feature_v2.py: This is the underlying script for the User B (no / does not know dream job) path.
- userb_test_jobs_graph.py: This is the set of unit tests built for the User B path. 