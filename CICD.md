# Test 

The project is automatically integrated with AzureDevOps ( free for GitHub Projects) - see https://alexandru360.visualstudio.com/BingoCards/_build?definitionId=2&_a=summary 

The tests are running in a Docker container( see Dockerize/ci_test.bat and , copied to local and the to Azure DevOps Test results

# Deployment 

## WebAPI

Web Api is deployed to Heroku automatically ( http://bingo-meeting-api.herokuapp.com/api/) . It is running yarn start from the root.


## WebSite

The Web Site is deployed on GitHub , from the /docs folder. To deploy, have Docker installed on PC, run /Dockerize/build_docs.bat and commit changes on GitHub.


## Console
Either grab artifacts from [Azure DevOps](https://alexandru360.visualstudio.com/BingoCards/_build?definitionId=2&_a=summary),either have Docker installed and run /Dockerize/build_console.bat or /Dockerize/bingo_cli.bat