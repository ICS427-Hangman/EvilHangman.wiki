# Home
## Name of the application: Hangman
## Home page screenshot:
<img width="1440" alt="Screenshot 2023-04-28 at 6 12 08 PM" src="https://user-images.githubusercontent.com/59854818/235282901-365390fe-a4eb-4574-97ed-294024df35f8.png">
A simple traditional Hangman game. Hangman is a word-guessing game. You will play against AI. The AI picks a word and you will set yourself a limit of chances of guess to guess the word that AI picks. Fewer the guess the better you are against AI! 

## Contact Us
Names of the group members
1) Zhixin Li - zhixinli@hawaii.edu
2) Kai He - hekai@uhunix.hawaii.edu
3) Gregory Wilder - gwilder@hawaii.edu
4) Malia Liu - malialiu@hawaii.edu

## User Guide
   1. To install the program, download the source code and install all requirements. 
<img width="402" alt="Screenshot 2023-04-28 at 6 21 50 PM" src="https://user-images.githubusercontent.com/59854818/235283355-4d197614-3fa3-41fe-a0a1-c66da9577892.png">

   2. In the Terminal, move to the directory inside the app folder.
   3. Enter the command "meteor npm run start"
   4. After the program loads, it will be running on http://localhost:3000/
<img width="1017" alt="Screenshot 2023-04-28 at 6 23 46 PM" src="https://user-images.githubusercontent.com/59854818/235283347-39eff008-e0a1-4a98-97f1-1c3c6966d234.png">
   5. Open a browser to http://localhost:3000/
   6. Register a user and begin playing!
<img width="1437" alt="Screenshot 2023-04-28 at 6 28 15 PM" src="https://user-images.githubusercontent.com/59854818/235283404-3a9e340a-c9da-4d35-9257-4d048240f7a7.png">

## Security notes, caveats, and disclaimers related to the usage of your software
   1. The challenges: developing securely takes planning, especially when the app is a web app. Developing web applications
is more complicated than initially thought. Making sure the database was only storing encrypted data was challenging.
   2. Surprises: The amount of work to get the security features working was more than we expected. 
   3. Important achievements you are proud of (if there are any you want to highlight): We are proud of the final project.
In the end, although personally identifiable information is collected, none is stored unless it is first one-way hashed.
Thus, even if a hacker were to breach the security, no usable information could be obtained. 
   4. Disappointments (if any): we were disappointed in how difficult it was to find a free system that could perform dynamic analysis.
      Additional free tools should be developed under GNU for those working on open-source projects. 
   5. Disclaimers/caveats etc: Because we relied heavily on Meteor if there are inherent flaws in Meteor's implementation,
the same flaws will affect this program.

@copyright
This project is being released under the GNU General Public License v3.
<be />
https://www.gnu.org/licenses/gpl-3.0.en.html