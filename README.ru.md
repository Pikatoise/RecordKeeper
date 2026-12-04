<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">RecordKeeper</h1>
<p align="center">Русскоязычное приложение для Windows, в котором можно вести заявки на закупки для кухни от черновика до исполнения.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Лицензия на код: MIT"></a>
  <img src="https://img.shields.io/badge/.NET-6-512BD4?style=flat-square" alt=".NET 6">
</p>
<p align="center"><a href="#возможности">Возможности</a> · <a href="#скриншоты">Скриншоты</a> · <a href="#быстрый-старт">Быстрый старт</a></p>

<p align="center"><img src="docs/assets/screenshots/kitchen-order.png" alt="Редактор заказа кухни с тремя вымышленными позициями, количеством, единицами измерения и примерными ценами"></p>

*Черновик заявки на закупку с вымышленными позициями.*

## О проекте

RecordKeeper создан в рамках производственной практики в 2022 году для учёта закупок кухонного отдела. Кухня отправляет заявки, бухгалтерия проверяет примерную стоимость, а кладовщик отмечает исполнение. Все роли работают с файлами в одной папке «Документы» Windows.

## Возможности

- Сотрудники кухни добавляют и удаляют позиции в черновике, отправляют заявку и следят за её статусом.
- Бухгалтеры проверяют примерную стоимость по категориям и по всей заявке, затем одобряют или отклоняют её.
- Кладовщики просматривают позиции и отмечают одобренные заявки как исполненные.
- Администраторы добавляют и удаляют локальные учётные записи, ищут и сортируют их по логину.

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light" alt="C#, .NET 6 и Windows Presentation Foundation (WPF)">
</picture>

## Скриншоты

<p align="center"><img src="docs/assets/screenshots/accounting-review.png" alt="Окно бухгалтерии с суммами по двум категориям, итогом 1000 и кнопками принятия и отклонения заявки"></p>

*Проверка примерной стоимости заказа в бухгалтерии.*

<p align="center"><img src="docs/assets/screenshots/warehouse-fulfillment.png" alt="Окно кладовщика с одобренной заявкой, тремя позициями и кнопкой отметки об исполнении"></p>

*Одобренная заявка, готовая к исполнению кладовщиком.*

## Быстрый старт

Понадобятся Windows, Git и [.NET 6 SDK для Windows](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) со средой выполнения Windows Desktop Runtime. Microsoft завершила поддержку .NET 6. При сборке пакет FontAwesome5 загружается из NuGet.

Клонируйте репозиторий, соберите и запустите приложение в PowerShell.

```powershell
git clone https://github.com/Pikatoise/RecordKeeper.git
cd RecordKeeper
dotnet build .\RecordKeeper.sln -c Release
dotnet run --project .\RecordKeeper\RecordKeeper.csproj -c Release --no-build
```

Приложение откроет русскоязычное окно входа и создаст файл `RecordKeeper\accounts.txt` внутри папки «Документы» Windows. Заявки сохраняются отдельными текстовыми файлами в `RecordKeeper\Orders` в той же папке. Пароли хранятся открытым текстом. В приложении есть встроенный вход администратора. Для примера используйте вымышленные учётные записи и заявки.

## Использование

После первого запуска закройте приложение и добавьте эти вымышленные учётные записи в пустой `accounts.txt`. Сохраните файл в UTF-8. Формат строки — `логин_пароль_роль`.

```text
demo-kitchen_demo-local_Kitchen
demo-accountant_demo-local_Accountant
demo-storekeeper_demo-local_Storekeeper
```

1. Запустите приложение и войдите как `demo-kitchen` с демонстрационным паролем `demo-local`. Откройте **Добавить заказ**. Введите вымышленное наименование, выберите единицу измерения и категорию, укажите количество и примерную цену за единицу целыми числами. Нажмите **Занести в заказ**, затем **Отправить**.
2. Закройте приложение и запустите его снова. Войдите как `demo-accountant` с тем же демонстрационным паролем, выберите заявку, проверьте суммы и нажмите **Принять**.
3. Закройте приложение и запустите его снова. Войдите как `demo-storekeeper` с тем же демонстрационным паролем, выберите одобренную заявку и нажмите **Заказ исполнен**. При следующем входе в окно кухни заявка будет выделена зелёным цветом.

## Лицензия

Авторский исходный код проекта распространяется по [лицензии MIT](LICENSE). [Пакет FontAwesome5 для WPF](https://www.nuget.org/packages/FontAwesome5/2.1.11) распространяется по лицензии MIT, а на иконки Font Awesome действуют [условия правообладателя](https://fontawesome.com/license/free). Условия повторного использования логотипа и значка приложения в репозитории не указаны.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
