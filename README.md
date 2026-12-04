<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">RecordKeeper</h1>
<p align="center">A Russian-language Windows app for tracking kitchen purchase requests from draft to fulfillment.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Code license: MIT"></a>
  <img src="https://img.shields.io/badge/.NET-6-512BD4?style=flat-square" alt=".NET 6">
</p>
<p align="center"><a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#getting-started">Getting started</a></p>

<p align="center"><img src="docs/assets/screenshots/kitchen-order.png" alt="Kitchen order editor with three fictional line items, quantities, units, and estimated prices"></p>

*Draft purchase request with fictional line items.*

## Overview

RecordKeeper was built during a 2022 student placement for a kitchen purchasing workflow. Kitchen staff submit requests, accountants review estimated costs, and storekeepers record fulfillment. The roles work with files in the same Windows Documents folder.

## Features

- Kitchen staff add or remove draft line items, submit requests, and track their status.
- Accountants review estimated totals by category and for the whole request, then approve or reject it.
- Storekeepers view request line items and mark approved requests as fulfilled.
- Administrators add and remove local accounts and can search or sort them by login.

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light" alt="C#, .NET 6 with Windows Presentation Foundation (WPF)">
</picture>

## Screenshots

<p align="center"><img src="docs/assets/screenshots/accounting-review.png" alt="Accounting view showing two category totals, a grand total of 1000, and buttons to approve or reject the request"></p>

*Accounting review of the estimated costs.*

<p align="center"><img src="docs/assets/screenshots/warehouse-fulfillment.png" alt="Storekeeper view with the approved request, three line items, and a button to mark the request as fulfilled"></p>

*An approved request ready for the storekeeper to fulfill.*

## Getting Started

You need Windows, Git, and the Windows [.NET 6 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/6.0), which includes the Windows Desktop Runtime. Microsoft has ended support for .NET 6. The build restores FontAwesome5 from NuGet.

Clone, build, and launch the app in PowerShell.

```powershell
git clone https://github.com/Pikatoise/RecordKeeper.git
cd RecordKeeper
dotnet build .\RecordKeeper.sln -c Release
dotnet run --project .\RecordKeeper\RecordKeeper.csproj -c Release --no-build
```

The app opens to the Russian sign-in screen. It creates `RecordKeeper\accounts.txt` under your Windows Documents folder. Orders are stored as individual text files under `RecordKeeper\Orders` in the same folder. Account passwords are stored in plain text, and the application has a built-in administrator login. Use fictional accounts and orders for the walkthrough.

## Usage

On a fresh run, close the app and add these fictional role accounts to the empty `accounts.txt`. Save the file as UTF-8. Each line uses the format `login_password_role`.

```text
demo-kitchen_demo-local_Kitchen
demo-accountant_demo-local_Accountant
demo-storekeeper_demo-local_Storekeeper
```

1. Launch the app and sign in as `demo-kitchen` with the demo password `demo-local`. Open **Добавить заказ** (Add request). Enter a fictional item, select a unit and a category, and use whole numbers for the quantity and estimated unit price. Choose **Занести в заказ** (Add to request), then **Отправить** (Submit).
2. Close and reopen the app. Sign in as `demo-accountant` with the same demo password, select the request, review the totals, and choose **Принять** (Approve).
3. Close and reopen the app. Sign in as `demo-storekeeper` with the same demo password, select the approved request, and choose **Заказ исполнен** (Mark fulfilled). The request appears green when you reopen the kitchen view.

## License

The project's original source code is licensed under the [MIT License](LICENSE). The [FontAwesome5 WPF package](https://www.nuget.org/packages/FontAwesome5/2.1.11) is MIT-licensed, and the Font Awesome icons retain their [upstream terms](https://fontawesome.com/license/free). Reuse terms for the bundled logo and application icon are undocumented.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
