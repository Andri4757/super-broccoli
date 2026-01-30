                                                How to run the application
Dependencies are already installed.
To run the password generator, open a terminal in the project folder and use:

                            ///node passwordGenerator.js///

You can also run the program with flags:

node passwordGenerator.js --help
node passwordGenerator.js --length 12
node passwordGenerator.js --numbers
node passwordGenerator.js --length 10 --lowercase --numbers

If no flags are provided, the program generates an 8-character password using lowercase letters by default.

******To run unit tests for the password generator:******

npm test

All tests are written using Jest and verify the behavior of the generatePassword function.

                                               Notes
This project was completed as a learning exercise.
The focus was on understanding how a CLI application works in Node.js and how to test core logic, not on memorizing code.
