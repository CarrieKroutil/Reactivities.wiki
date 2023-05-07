# Install Tools 

**IDE:** Download and install IDE of your choosing. Options to consider:

- For React development or all your IDE needs, use VSCode - https://code.visualstudio.com/download.

- For API development, use [Visual Studio 2022](https://visualstudio.microsoft.com/) or Rider https://www.jetbrains.com/rider/ by JetBrains.

**.NET 7.0:** Download and install .NET - https://dotnet.microsoft.com/en-us/download. 

**.NET SKD:** Download and install - https://dotnet.microsoft.com/en-us/download/dotnet/sdk-for-vs-code 

**Package Manager for OS:** [Homebrew](https://brew.sh/) or [Chocolatey](https://chocolatey.org/)

**Git:** Download and install Git - https://git-scm.com/. Or use Package Manager:

- Homebrew: `brew install git`
    - [Install XCode Command Line Tools](https://mac.install.guide/commandlinetools/2.html) (mac specific step) if needed. 
- Check success: `git --version`.

Inform git of the user to perform tasks:

- `git config --global user.name "NameHere"`
- `git config --global user.email "NameHere@gmail.com"`


**Nodejs:** Download and install node v18+ … but rather than installing directly from https://nodejs.org/en, use a Node Version Manger (nvm) to toggle which version is used at user or project level. [Mac nvm](https://github.com/nvm-sh/nvm) and [Windows nvm](https://github.com/coreybutler/nvm-windows)

- Run the command `nvm --version` to verify setup.

**Postman:** Download and install Postman: https://www.postman.com/downloads/.

# VSCode Extensions 

Install these extensions to create a more robust IDE, similar to Visual Studio.

- C# for Visual Studio Code (powered by OmniSharp) | Publisher: Microsoft
    - https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp

- C# Extensions | Publisher: JosKreativ
    - https://marketplace.visualstudio.com/items?itemName=kreativ-software.csharpextensions
    - Add custom settings by right-clicking on installed extension → Extension Settings:
        - Update “Private Member Prefix” to contain _
        - Uncheck “Use This for Ctor Assignments”

- NuGet Gallery | Publisher: pcislo
    - https://marketplace.visualstudio.com/items?itemName=patcx.vscode-nuget-gallery

- SQL Server (mssql) | Publisher: Microsoft
    - Description: Develop Microsoft SQL Server, Azure SQL Database and SQL Data Warehouse 
    - https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql

- SQLite | Publisher: alexcvzz
    - https://marketplace.visualstudio.com/items?itemName=alexcvzz.vscode-sqlite