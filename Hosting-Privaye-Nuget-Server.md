# Project setup


Ensure you have installed the latest version of the Azure Artifacts credential provider from the "Get the tools" menu.

# Add a nuget.config file to your project, in the same folder as your .csproj or .sln file

<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="Lucas-Technology-Services" value="https://pkgs.dev.azure.com/Lucas-Technology-Services/_packaging/Lucas-Technology-Services/nuget/v3/index.json" />
  </packageSources>
</configuration>

# Restore packages
Run this command in your project directory

nuget.exe restore

# Publish packages

Publish a package by providing the package path, an API Key (any string will do), and the feed URL

nuget.exe push -Source "Lucas-Technology-Services" -ApiKey az <packagePath>
