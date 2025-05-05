## Content 
1. [Submit New Calculation Job](#submit-new-calculation-job)
2. [TODO](#todo)
3. [Test](#test)

## Submit New Calculation Job
When a user creates a new calculation, they will first need to fill in a form with all the parameters for the calculation and then send a post request to the back end. The back end would then create a new entry in the Jobs table with the parameters submitted, if the source of the file that is submitted is uploaded from the user and not from an existing calculation, a new entry in the Structures table would also be created as well as a new entry in the s3 bucket would be uploaded.

## TODO
1. Buttons to add a file by using 3rd party database or from previous calculation is currently commented out as the specification have not been fully flushed out. 
2. The help icons beside each field on the form would also need to be discussed on what description should be put beside each one.
3. In the more settings drop down, the values for wave theory are just placeholders, and need to get specifications on what values to put as well as what other fields should be included in the more settings section.
4. Finish corresponding documentation.

## Test
Sample testing data: UI/src/assets/1aho.pdb