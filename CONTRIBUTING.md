Contribution guidelines
Welcome Contributors!
Thank you for considering contributing to the centralized repository. This document outlines the guidelines for contributing to the development of Shipping Rates and Calculations.

Code style
Please follow the coding style and conventions used in the existing codebase. This helps maintain consistency across the project.

Documentation
Ensure that your contributions are well-documented. Include comments in your code where necessary and provide a clear and concise description of your changes in the pull request.

Testing
Before submitting a pull request, make sure your changes have been tested thoroughly. Include relevant test cases and ensure that existing tests pass.

Issue tracker
Check the issue tracker for any open issues or feature requests. If you're working on something, please comment on the issue to let others know.

Code review
All contributions will go through a code review process. Be open to feedback and be willing to make changes if necessary. Code reviews help maintain code quality and consistency.

Thank you for your contribution!
Commit this file to your repository.
PP7.png

Click on Code to go to the repository home page.

Your project now contains Contribution Guidelines as well.

Task 5: Create a new branch.
Click on the Branches tab in your repository.
PP8.png

Now, click on New Branch and enter the branch name as Shipping_Calculation, then click Create New Branch

This will be used for adding your Shipping Calculation code.

Task 6: Add the Shipping Calculation code in this branch.
Change to the Shipping_Calculation branch by selecting it from the dropdown.

Create a new file named Shipping_Cost_Calculator.py.

Add the following code in the new file:

python

# Shipping Cost Calculator

## Input package weight and shipping rate
weight = float(input("Enter the package weight in kilograms: "))
rate = float(input("Enter the shipping rate per kilogram: "))

## Calculate shipping cost
shipping_cost = weight * rate

## Display the result
print(f"Shipping Cost: {shipping_cost} USD")
Ensure that the radio button to Commit directly to the Shipping_Calculation branch is selected and click Commit changes.

The Shipping_Calculation branch now contains the Shipping_Cost_Calculator.py file.

Task 7: Create a pull request to the main branch.
Go to the Pull request tab and click on Compare & pull request.

Add an appropriate commit message and click on Create pull request.



Task 8: Merge the branch to the main branch.
Click on Merge pull request.



Click on Confirm merge.

The successfully merged changes will be shown in the Github UI as below:




You will see the below message once the branch is merged.



Check to see that your project now contains the Shipping_Cost_Calculator.py file as well.



Congratulations
In this lab you have created a repository in your GitHub account with a README.md file and a License. You have then edited the README file and added Code of Conduct, and Contribution Guidelines. Further, you have committed these files to your repository. Finally, you have added the Shipping logistics calculator file to a new branch, and merged it to the main branch using a Pull Request.

Author(s)
Nikesh Kumar
K Sundararajan


