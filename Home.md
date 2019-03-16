## First Launch 

### Make sure you have installed

***

1. .NET Core SDK
2. Node.js 
3. npm 
4. Angular CLI 

Lets check it all 

> dotnet --version    
> node --version  
> npm --version   
> ng --version    

### Build and launch

***

1. Build the .net core project 
`C:\_git\ListOfTours\ListOfTours>dotnet build` 
2. Build the Angular project 
`C:\_git\ListOfTours\ListOfTours\ClientApp>npm run-script build`
3. Run both projects
`C:\_git\ListOfTours\ListOfTours\ClientApp>npm start`
`C:\_git\ListOfTours\ListOfTours>dotnet run --urls=http://localhost:50503/`
or via Visual Studio in debug mode 