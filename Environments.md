# Test Environment vs Production Environment
> On a second \.yaml file, there will be an action trigger for those that push to a \"testing\" branch.  This is where all the testing and bug fixes will 
> be discovered, fixed, and tested again. 
> This trigger will be set to fire in the __Testing Environment__
> The way I set up this Azure Web App and the related secret means that this Deployment is a CI/CD deployment. 
> Any change to the code and its subsequent push triggers the workflow, and once that has been approved the changes are automatically deployed to the Azure > Cloud
> Click [here](https://github.com/A-Mac2513/A-Mac2513-Press_Your_LucK.github.io/commit/4f0e120641bad701bd5e85492cf74a18ed0b833f) to see a commit of a change I made post deployment, along with the Workflow associated with that commit/push [here](https://github.com/A-Mac2513/A-Mac2513-Press_Your_LucK.github.io/actions/runs/4357081810)