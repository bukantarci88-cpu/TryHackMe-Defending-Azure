# Defending Azure: Azure DevSecOps

### Task 1 - Introduction

This advanced module assumes knowledge of concepts like CSPs, container technologies, DevSecOps processes, and IaC. 

### Task 2 - Azure DevSecOps

As more organizations adopt **CI/CD**, securing both on-premises and cloud-based build/deployment environments has become a key responsibility for DevSecOps engineers. While **on-premises CI/CD** provides complete control over hardware, configurations, and network isolation (often required for strict compliance), **cloud-based CI/CD** offers fast, easy-to-manage deployments, high scalability, and pay-as-you-go cost efficiency. Choosing between them depends on the specific application and organizational needs. Although cloud environments don't grant full hardware control, they can still be secured effectively by applying cloud-specific security practices and using the right tools and services such as those covered in **Azure DevSecOps**.

**Azure DevSecOps**

With the scope set at cloud-based CI/CD, let's narrow it even further. The responsibilities of DevSecOps engineers can differ depending on whether the cloud-based CI/CD installation is **Self Managed** (the cloud-hosted infrastructure that you would install and manage CI/CD software on) or **Fully Managed** (you are provided with an out-of-the-box pre-installed CI/CD pipeline). For this room/module, we focus on a fully managed CI/CD suite and the greater cloud environment in which it is hosted. The chosen CSP for this module is Azure; you will be placed into a realistic DevOps project, which will need to be secured over the coming rooms using DevSecOps practices. The following task will brief you on your DevSecOps mission and give you the keys to your new Azure home.

**Answer the questions below**

> Which solution would give you more control over your environment?
> 

On-premises

> Which solution is ideal for environments which to scale up or down rapidly?
> 

Cloud

### Task 3 - Welcome to Azure

The DevOps project may default to your local language, so you may follow these steps if you prefer to switch it to English. Start by clicking the profile icon in the top right of the project page, then click "View account". From here, follow these steps:

1. Click on "User settings".
2. Click on "Time and Locale".
3. Change the language to English (or your preferred choice) using the drop-down.
4. Click the "Save" button.

As a DevSecOps Engineer, you won’t exactly be architecting the infrastructure or organisational structure, that would most likely be done by the architecture team. However, before we plunge you into an Azure environment, we’re going to break down exactly where you’re being placed so you have some context. Here is a very high-level architecture diagram which shows exactly where you will be operating throughout the course of this room (and module). A DevOps organisation, thmdevops, was first created for this module. Inside this organization can be defined one or many projects. A project was spun up for you when you clicked Join Lab. When working inside this project, a project admin may have defined one or many teams and one or many repos to store source code.

The first thing that should be introduced here is Azure DevOps. Azure DevOps is a set of cloud-hosted DevOps services that Azure collects into a single SaaS platform that streamlines the process of developing an application/software in the cloud by making it easier to collaborate across teams on a project with all the services you need collected in one place. 

The Azure services that collectively make up Azure DevOps are:

- **Azure Boards**: This service allows for agile work planning and tracking using Scrum and Kanban methods and also allows for dashboard visualisation. Project managers would use this to visualise and plan ongoing efforts. As a DevSecOps Engineer, you are likely to only interact with this service when assigned work items to work on in your daily Scrum call if that's the method being used. If curious, more can be found about Azure Boards [here](https://learn.microsoft.com/en-us/azure/devops/boards/get-started/what-is-azure-boards?view=azure-devops).
- **Azure Repos**: This service provides Git repositories and Team Foundation Version Control ([TFVC](https://learn.microsoft.com/en-us/azure/devops/repos/tfvc/what-is-tfvc?view=azure-devops)) so your code can be source-controlled. This will be where you access the source code and, as a DevSecOps Engineer, ensure that it is secured.
- **Azure Pipelines**: Your application will be built and released in Azure Pipelines, which supports CI/CD and is language and platform-agnostic.
- **Azure Test Plans**: A collection of tools that can be used to test your application.
- **Azure Artefacts**: This is integrated package management, allowing teams to share packages such as Maven, npm, NuGet, Python, and more.

![Azure DevOps project overview page, showing all 5 services labelled 1 through 5 in order of how they appear](https://cdn-images.tryhackme.com/user-uploads/6228f0d4ca8e57005149c3e3/room-content/6228f0d4ca8e57005149c3e3-1739185855182.png)

Once you are in the project, you will see the full DevOps suite of services available at the click of a button. As discussed above, those services (respectively as numbered in the screenshot) can be accessed by clicking:

1. Boards
2. Repos
3. Pipelines
4. Test Plans
5. Artefacts

**Answer the questions below**

> Which Azure DevOps service would you use to access source code?
> 

Azure Repos

> If your teammate was looking to share a python package with you (and the rest of the team), which Azure DevOps service would they use?
> 

Azure Artefacts

> In which Azure DevOps service would your application be built and released?
> 

Azure Pipelines

### Task 4 - Azure Repos

Azure Repos has the following features:

- The **support of different version control systems**, including popular ones like **Git** and **Team Foundation Version Control** (TFVC), makes version control a seamless process for developers familiar with these systems.
- Given that Azure DevOps provides a collection of cloud-hosted services, it makes sense that **Azure Repos can be integrated** with these other services, making for an efficient development and deployment process.
- As is common with version control tools, Azure Repos allows for the **branching** of source code and subsequent **merging**.
- Azure Repos offers **security features** that can help **protect source code**, some of which will be covered in this task.
- Azure Repos has many features that facilitate team **collaboration**, such as code review features and feedback mechanisms. With these features, Azure Repos can support small teams as well as large organisations.

With the basics of Azure Repos covered, let's take a tour of what we have available to use in the Azure Repos service. First, click on the Repos button within our project:

![The button needed to be clicked to access the Azure Repo service](https://cdn-images.tryhackme.com/user-uploads/6228f0d4ca8e57005149c3e3/room-content/6228f0d4ca8e57005149c3e3-1739186305882.png)

Once here, click the drop down menu (denoted as number 9 on the below image) and change the repo to repo-AZURE_LAB_ID. Then, you’ll see the following. Let's break down what is available to us in this service:

![All of the various features/options in the Azure Repo service](https://cdn-images.tryhackme.com/user-uploads/6228f0d4ca8e57005149c3e3/room-content/6228f0d4ca8e57005149c3e3-1739186844173.png)

1. **Files** allows you to see the code stored with your repo.
2. **Commits** gives you a detailed history of commits to your repo.
3. **Pushes** can be found here; In Azure Repos, a push is the action of uploading your local commits to a remote repository, updating it with your latest changes.
4. **Branches** allows you to view the current branches and can also show if any branches have gone stale.
5. **Tags** mark a point in history that is relevant to the repository, here you can view this repo's current tags (if any).
6. **Pull requests** can be found here. When a user changes the code in a repository, they may make a pull request, which, when approved, will merge their changes to the target branch.
7. **Advanced Security** is where you can find a variety of natively embedded security features, such as secret scanning, dependency scanning, and code scanning.
8. **Project settings** is where you can access various controls over the repo and more. This includes some key features that can be used to secure the repo code.
9. This drop-down allows you to change repo (if you have multiple repos).
10. Allows you to change the active branch (if you have multiple branches).
11. This is the current repo; below you can navigate through the repository code.

**Azure Repos Security**

The first security practice we’re going to take a look at is branch policies. Branch policies can be used to protect and secure important branches during the development process by allowing you to:

- Require a **minimum number of reviewers** before a branch can be merged.
- Require a **minimum number of approvers** before a branch can be merged.
- Require a **minimum number of successful builds** before a branch can be merged.
- Require a **linked work item** (used to track different kinds of work in Azure Boards) before a branch can be merged.

Having your code stored within an Azure Repo vs a third-party repo such as GitHub has the key advantage of leveraging the cloud-native security model that Azure DevOps has. In other words, because the Azure Repo service operates within the Azure tenant, everything a DevSecOps engineer has to deal with on a day-to-day basis (such as security configurations, access controls, etc) is managed directly within the organisation's existing Azure infrastructure. This helps reduce the risk of external account compromises affecting your code/repos, which would be more likely to happen when using third-party services like GitHub.

As well as implementing branch policies, there are other best practices you can follow to secure an Azure Repo, including:

- Creating branch protection rules: Branch protection rules can work alongside branch policies to secure source code in Azure Repos. Instead of enforcing change management standards, branch protection rules can help ensure that only certain authorised users can approve changes.
- As with all source code security, one of the most important things to watch out for as a DevSecOps Engineer is any sensitive information that someone is attempting to commit to avoid it being merged into the repository’s main branch and its history.

**Answer the questions below**

> What Azure Repo security practice allows you to secure important branches by, for example, requiring a minimum number of approvers?
> 

Branch Policies

> What would you use to ensure only certain authorised users can approve changes?
> 

Branch Protection Rules

### Task 5 - Azure Pipelines

Azure Pipelines is a cloud-based service, and as mentioned in a previous task, it is part of the Azure DevOps suite. As you might expect, this "does what it says on the tin" service enables users to build, test, and deploy their applications, heavily supporting the CI/CD process. As per Azure, this Azure Pipelines service boasts many benefits for those working in a DevSecOps-enabled workspace:

- Azure Pipelines is language and platform agnostic, supporting .NET, Java, Javascript, Python, Terraform and more
- Pipelines can be deployed to different targets at the same time.
- The Azure Pipelines service (just like Azure Repos) integrates seamlessly with the other services included in the Azure DevOps suite. We will see instances of what this integration can look like towards the end of the task. Its integration capabilities also extend beyond the Azure DevOps suite and work with platforms like GitHub.
- The build process works on Linux, Windows, and macOS.

![The Azure Pipelines service , with the options labelled as they appear in the sidebar](https://cdn-images.tryhackme.com/user-uploads/6228f0d4ca8e57005149c3e3/room-content/6228f0d4ca8e57005149c3e3-1739204257290.png)

Let's break that down, shall we:

1. **Pipelines** is the screen open in the screenshot where you can view recent pipelines as well as create a new pipeline
2. **Environments** can be created here, which can represent stages in your deployment pipeline (for example, dev, stage, and prod). Essentially, environments are a collection of resources that can be targeted by a pipeline.
3. **Library** is a central storage for assets like secure files, variable groups, and credentials that can be reused across multiple pipelines.
4. The **New Pipeline** button is used to create a new pipeline.

**Running a Pipeline in Azure Pipelines**

First, let's take a look at the YAML code that makes up the FinkFactory pipeline. It's a pipeline which deploys their eStore web application:

```bash
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  azureSubscription: 'azure subs'
  appName: 'DevOpsShopPipeline'
  resourceGroup: 'test-for-pipeline'
  location: 'uksouth'
  sku: 'F1'
  runtimeStack: 'PHP:8.3'
  packagePath: '$(Build.ArtifactStagingDirectory)/app.zip'

steps:

- task: AzureCLI@2
  displayName: 'Create App Service if not exists'
  inputs:
    azureSubscription: $(azureSubscription)
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      if ! az webapp show --name $(appName) --resource-group $(resourceGroup) &> /dev/null; then
        echo "App Service does not exist. Creating..."
        az appservice plan create --name $(appName)-plan --resource-group $(resourceGroup) --location $(location) --sku $(sku) --is-linux
        az webapp create --name $(appName) --resource-group $(resourceGroup) --plan $(appName)-plan --runtime "$(runtimeStack)"
      else
        echo "App Service $(appName) already exists."
      fi

- task: AzureCLI@2
  displayName: 'Set PHP Version for App Service'
  inputs:
    azureSubscription: $(azureSubscription)
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      az webapp config set --name $(appName) --resource-group $(resourceGroup) --linux-fx-version "PHP|8.3"

- script: |
    echo "Installing dependencies..."
    composer install --no-dev --optimize-autoloader
  displayName: 'Install PHP dependencies'

- task: ArchiveFiles@2
  displayName: 'Archive App Files'
  inputs:
    rootFolderOrFile: '$(Build.SourcesDirectory)'
    includeRootFolder: false
    archiveType: 'zip'
    archiveFile: '$(Build.ArtifactStagingDirectory)/app.zip'
    replaceExistingArchive: true

- task: AzureWebApp@1
  displayName: 'Deploy App to Azure'
  inputs:
    azureSubscription: $(azureSubscription)
    appName: $(appName)
    package: $(packagePath)
    deploymentMethod: 'runFromPackage'

- script: |
    echo "Running post-deployment commands..."
    composer install --no-dev --optimize-autoloader
  displayName: 'Run Composer Install Post Deployment'
```

Let's break that down:

- The file starts with a `trigger:` that references the main branch. This means the pipeline will trigger automatically whenever changes are pushed to the main branch.
- Next up, the `pool:` is referenced. This is where the agent pool where the pipeline will run is defined. You can see that this pipeline will run on a Linux-based machine using the latest Ubuntu image.
- The `variables:` section stores reusable values that can be referenced throughout the pipeline. Here, we are defining the variables we need to deploy our code to an Azure App Service (this will be expanded on shortly).
- The next part of the pipeline YAML mentions `steps:`. These steps are the tasks and scripts that are needed to create, configure, and deploy our resources via an Azure App Service.

**Azure Apps Service & App Service Plans**

The Azure App Service has some key features which make it the go-to choice for deploying their web application, including:

- You can Dockerise your application and host a custom Linux or Windows in-app service; you can also run sidecar containers of your choice, which, from a security perspective, can help in many contexts, for example, overcoming the DFIR obstacles that come with an ephemeral containerised environment.
- Azure App Service can guarantee high availability, as apps are hosted across the global Microsoft data centre infrastructure and can be scaled up or out either manually or automatically.
- Authentication can be done using the built-in Authorisation component, with authorisation possible using federated identity providers (such as Microsoft Entra ID), Google, Facebook, X, or Microsoft accounts.
- Azure App Service has many features beneficial from a security perspective, including compliance (ISO, SOC, PCI), creation of IP restrictions and managed service identities, and protection against subdomain takeovers.

**Azure Artefacts & Test Plans**

**Azure Artefacts** - Azure artefacts allow developers to store all their dependencies in one place. Developers can create “feeds” that act as repositories for storing, managing, and sharing packages with your team, organisation, or publicly.

**Azure Test Plans** - Azure Test Plans is a browser-based test management solution that allows a team to perform various types of testing on their application, including manual testing, UAT, exploratory testing, and stakeholder feedback. Azure test plans can be automated by integrating them into CI/CD pipelines. You can associate test plans or test cases with build or release pipelines and add pipeline tasks to capture and publish the test results.

**Answer the questions below**

> The Azure App Service runs within a what?
> 

Azure App Service plan

> Azure App Service has some security benefits, including the ability to protect against which vulnerability?
> 

Subdomain takeover

### Task 6 - Securing Azure Pipelines

You have been assigned to review the deployment YAML, adding security controls you feel are missing. To do this, we will add a task to the deployment YAML. Tasks have been explained previously, but to create a new one, let's drill down and define one of the existing tasks in more detail:

```bash
- task: AzureCLI@2
  displayName: 'Create App Service if not exists'
  inputs:
    azureSubscription: $(azureSubscription)
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      if ! az webapp show --name $(appName) --resource-group $(resourceGroup) &> /dev/null; then
        echo "App Service does not exist. Creating..."
        az appservice plan create --name $(appName)-plan --resource-group $(resourceGroup) --location $(location) --sku $(sku) --is-linux
        az webapp create --name $(appName) --resource-group $(resourceGroup) --plan $(appName)-plan --runtime "$(runtimeStack)"
      else
        echo "App Service $(appName) already exists."
      fi
```

The key parts of this task to understand going forward are:

- `task: AzureCLI@2` - This tells Azure that this is going to be a task that uses the Azure Command Line Interface
- `displayName: 'Create App Service if not exists'` - This is the human-readable name for the task, which will be shown in the UI and the pipeline logs
- `inputs:` - As you might assume, this is where the inputs for the AzureCLI task will be defined under
- `azureSubscription: $(azureSubscription)` - This uses the azure subscription defined in the variables section to authenticate the task
- `scriptType: 'bash'` - This tells Azure that the script we are about to give it is written in bash (although Azure CLI also supports PowerShell)
- `scriptLocation: 'inlineScript'` - Here, we are telling Azure that the script is located within the YAML file itself rather than an external bash file
- `inlineScript: |` - Finally, we provide the inline script to Azure (the `|` is required as it spans multiple lines). What follows is a series of Azure CLI commands that check if an Azure App Service exists. If not, it creates the App Service Plan and App Service

Now that we understand this task in more detail, let's create a very similar task named 'Apply Security Controls to App Service'. This task will be identical to the one above with some minor differences:

- Different displayName
- The Azure CLI commands run will be different
- The Azure CLI commands can be run without being in an if-else block (the if / fi bookmarking it)

It enforces HTTPS and a minimum TLS version. Here is what that task would look like:

```bash
- task: AzureCLI@2
  displayName: 'Apply Security Controls to App Service'
  inputs:
    azureSubscription: $(azureSubscription)
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      az webapp config set --name $(appName) --resource-group $(resourceGroup) --httpsOnly=true --min-tls-version 1.2
```

Access the Azure Repo service (1), then navigate to the 'deploy-web-app.yml' file and click the **Edit** button (3). This will allow you to make changes to the YAML file. Add the above task under the "Set PHP Version for App Service" task.

![How to access the deployment YAML , and edit it](https://cdn-images.tryhackme.com/user-uploads/6228f0d4ca8e57005149c3e3/room-content/6228f0d4ca8e57005149c3e3-1739209089787.png)

Once you have made those changes, click the blue '**Commit**' button (where the edit button was), and confirm by clicking '**Commit**' again. With that, you have implemented some security controls around the Azure App Service, making the deployment pipeline more secure. One thing to note was that we could merge into main without creating a pull request or requiring reviewers. This is not best practice and can lead to developers or engineers breaking the code and even introducing vulnerabilities in the process. It was mentioned in an earlier task that branch policies can be implemented, one of which gives the ability to require a minimum amount of reviewers. Let's look at how to do that now.

First, navigate to the **Branches** tab, which is located on the left panel. Once there, you should see the main branch as the only existing branch. We want to implement a branch policy on this branch; to do so, click the ellipsis (1) followed by **Branch policies** (2).

![How to access branch policies](https://cdn-images.tryhackme.com/user-uploads/6228f0d4ca8e57005149c3e3/room-content/6228f0d4ca8e57005149c3e3-1739192532040.png)

Once in the branch policy menu, click the toggle button to require a minimum number of reviewers. Here, there are multiple options we can alter/enable, for example, the number of reviewers (which we can keep at 2), and if we wanted to allow requestors to approve their own changes, we could check the appropriate box. However, to keep our controls stricter, let's keep this unchecked. You can navigate back to the repo (by clicking on the Azure Repos logo) once this has been checked and the changes will be saved.

**Answer the questions below**

> Azure CLI supports bash and what other language?
> 

PowerShell

> What flag is used in the Azure CLI command/script to enforce HTTPS on the Azure App Service?
> 

--httpsOnly=true

> We were able to require a minimum amount of reviewers using a what?
> 

branch policy

### Task 7 - Conclusion

 **In the process, we have covered:**

- The benefits of hosting a web application in a cloud-hosted environment
- Azure DevOps and it's landscape
- Azure Repos service and some security considerations
- Azure Pipelines, Azure YAML Pipelines, and Azure App Services / App Service plans
- Methods of securing a web application running in an Azure web applications and how to implement some basic branch policies
