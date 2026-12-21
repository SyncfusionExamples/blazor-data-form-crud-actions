# Blazor DataForm CRUD Actions

## Project Overview
This sample demonstrates how to perform CRUD operations using the Syncfusion [Blazor Data Form](https://www.syncfusion.com/blazor-components/blazor-data-form) component. The application provides an employee management interface to add, edit, and delete records through a Data Form displayed in a dialog.

## Features
- Uses the Syncfusion `SfDataForm` component to create and edit employee records.
- Opens the Data Form in a Syncfusion dialog for add and edit operations.
- Automatically generates form items for the employee model.
- Applies data annotation validation through `DataAnnotationsValidator`.
- Uses employee service methods to add, update, retrieve, and delete records.
- Displays the employee records in a table with Edit and Delete actions.
- Refreshes the employee list after CRUD operations.

## Prerequisites
Ensure the following requirements are met before running this project:
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/), or [Visual Studio Code](https://code.visualstudio.com/) with the C# Dev Kit extension

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/blazor-data-form-crud-actions.git
```
### Run the Application
**Visual Studio 2026**

1. Open the cloned repository folder.
2. Open the solution file:

   `BlazorDataFormCRUD.sln`

3. Restore the NuGet packages by rebuilding the solution.
4. Set the startup project to:

   `BlazorDataFormCRUD`

5. Build the solution.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the employee records and CRUD actions are displayed.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd blazor-data-form-crud-actions
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the employee records and CRUD actions are displayed.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Data Form getting started documentation](https://blazor.syncfusion.com/documentation/data-form/getting-started)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
