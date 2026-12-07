# 🔄 Blazor Pivot Table: Custom Excel Cell Value Export

[![License](https://img.shields.io/badge/license-SEE%20LICENSE-blue.svg)](https://www.syncfusion.com/content/downloads/syncfusion_license.pdf)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4.svg)](https://dotnet.microsoft.com/)
[![Visual Studio](https://img.shields.io/badge/Visual%20Studio-2022-5C2D91.svg)](https://visualstudio.microsoft.com/)
[![Syncfusion](https://img.shields.io/badge/Syncfusion-Blazor%20PivotTable-FF6B35.svg)](https://www.syncfusion.com/)

> **Customize cell values during Excel export** — Learn professional techniques for enhancing Pivot Table data formatting and applying custom transformations when exporting to Excel using Blazor and Syncfusion components.

## 📊 Overview

This example demonstrates how to customize cell values in a [Blazor Pivot Table](https://www.syncfusion.com/blazor-components/blazor-pivot-table) during Excel export operations. Apply custom formatting, data transformations, and conditional logic to enrich exported data with dynamic calculations and styled output.

## ✨ Key Features

- ✅ **Cell Value Customization**: Transform and format cell values during export
- ✅ **Blazor Integration**: Seamless Syncfusion Pivot Table component usage
- ✅ **Custom Formatting**: Apply number, date, and text formatting rules
- ✅ **Data Transformation**: Real-time calculations and logic during export
- ✅ **Export Functionality**: Direct Excel export with customized outputs

## 🛠 Technology Stack

- **Framework**: ASP.NET Core Blazor (Server-Side)
- **Language**: C# 14
- **.NET Version**: 10.0+
- **UI Components**: Syncfusion.Blazor.PivotTable v35.2.12
- **Excel Engine**: Syncfusion.Blazor components

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomizingCellValue.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomizingCellValue.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## 🚀 Usage

1. Interact with the Pivot Table UI
2. Configure rows, columns, and value fields
3. Modify cell data as needed
4. Click **Export to Excel** to download
5. Open the Excel file to see custom-formatted cell values

## 🧩 Project structure

```
├── Components/
│   ├── App.razor            # Root HTML document
│   ├── Routes.razor         # Router
│   ├── Layout/              # MainLayout, NavMenu
│   └── Pages/
│       └── Home.razor       # Main Pivot Table UI
├── appsettings.json         # Configuration
└── Program.cs               # Startup setup
```

## 💡 Configuration

Modify `appsettings.json` and `appsettings.Development.json` to customize:
- Logging levels
- Environment-specific settings
- Export paths

## 🆘 Troubleshooting

**Pivot Table not rendering?**
- Verify Syncfusion packages installed
- Check browser console for errors

**Export not working?**
- Ensure export directory has write permissions
- Confirm Syncfusion license is valid

## 📚 Resources

- [Syncfusion Blazor Pivot Table Docs](https://help.syncfusion.com/grid-sdk/blazor/pivot-table/getting-started)
- [Project Repository](https://github.com/SyncfusionExamples/)

## 📄 License

This project is licensed under the **Syncfusion Community License**. See [Syncfusion License](https://www.syncfusion.com/content/downloads/syncfusion_license.pdf) for details.

## 🆘 Support

Need help? Check the troubleshooting section or visit [Syncfusion Support](https://www.syncfusion.com/support/)
