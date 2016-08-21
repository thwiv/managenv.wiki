The point of this project is to give small to medium sized teams the ability to manage Environment Variables in a sane way.   

We all know that you shouldn't be checking .env files into source control. There's the possibility of secret information being shared, and there's plenty of different versions of files for different environments (Development, Testing, Stage, different production servers, etc) that makes it a bit unruly. So I've looked into some of the other solutions, specifically Ansible, Capistrano, and Chef. They are all fantastic solutions for what they do, but are a little over-complicated for what I need, and also still require a single person to manage these variables. Our team has been adding and changing these so often, it's getting really annoying to deal with as the Software Engineer in the company who does the DevOps stuff.  

So I'm writing this simple environment variable manager, ManagEnv. The goals are:
1. To provide an encrypted database in order to store and update environment variables among a team
2. Allow parent-child relationships in order to decrease the amount of work.
3. Allow importing current .env files into the system
4. Allow a command-line component to make this usable in deployment scripts

If it works for you, fantastic. If not, try one of those other guys I listed. They're all fantastic tools.

A note: This tool is meant to use in a private network environment. I would not host this on a public web server because of the possibility of the data being compromised.