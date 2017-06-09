With the release of VS 2017 tooling we now have a single template consumed by 2 hosts (Portal and visual studio). Both hosts expect the template in different formats (class vs script). The template essentially has the same code but requires different artifacts to support both the hosts. I have updated the templates build and test infrastructure to address this and streamline the overall process to creating a template for both hosts. Here is a quick rundown of the updated process.

# Build Process
![build](https://user-images.githubusercontent.com/8119379/26955640-efc56b42-4c6c-11e7-9659-5ce065717ff8.JPG)

## Build Summary – Visual Studio Build
1. Execute the dotnet templating engine (used by build for file transformation) to fetch the relevant part of the code file
2. Apply Code formatter to properly indent the code
3. Package the files as required by the dotnet templating engine (used by Visual Studio 2017)
    - Individual Template 
        - Run.cs
        - .template.config/template.json
        - .template.config/vs-2017.3.host.json
        - .template.config/vs-2017.3/function_f.png
4. Execute build for project template, this creates a NuGet package for Visual Studio project template
5. AppVeyor executes this build on every commit. Publish the packages from AppVeyor at the time of release
6. Visual Studio manually fetches these files at the moment but they are going to update so that it picks up the NuGet packages from a feed.

## Build Summary - Portal Build
1. Execute the dotnet templating engine (used by build for file transformation) to fetch the relevant part of the code file
2. Apply Code formatter to properly indent the code
3. Rename the all the code files .cs to .csx
4. Package all the templates along with the templates additional artifacts required by the portal. Below is the list of files require by portal
    - Individual Template
        - Run.csx
        - Metadata.json
        - Sample file.dat
        - Function.json
    - Artifacts (common to all templates combined)
        - Documentation
        - Resources files
        - Binding.json
5. Extract the package contents for use. This package will be directly integrated into the portal so extraction is not required.
6. Portal’s template webjob executes the template build and copies the release bit for use.
7. Additionally the solution also generates the files needed for testing the templates from portal.