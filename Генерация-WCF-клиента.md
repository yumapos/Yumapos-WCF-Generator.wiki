Генерация клиента для WCF сервиса.

---
* [0. Как использовать](#common)
* [1. Конфигурация](#config)
* [2. Примеры](#example)

---
<a name="common"></a> 
## Как использовать

* Выбрать сервис для генерации

* Создать проект куда будет сохранен генерированный клиент

* Создать внутри проекта папку ServiceReferences\CompletedEventArgs (автоматически не создается)

    * Можно создать ```partial``` интерфейс будущего клиента

    * Можно Создать ```partial``` класс будущего клиента

* Отредактировать файл конфигурации (см. раздел [конфигурация](#config))

* В результате будет созданы файлы с расширением **.g.cs**

---

<a name="config"></a> 
## Конфигурация

Для настройки используется секция "wcfClientGenerator" в app.config:
```XML
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
...
<configSections>
    ...
    <!-- Cofiguration of generation  wcf client-->
    <section name="wcfClientGenerator" type="WCFGenerator.WcfClientGeneration.Configuration.WcfClientGenerator, WCF-Generator"  />
    ...
  </configSections>
</configuration>
...
<!-- Cofiguration of generation  wcf client-->
   <wcfClientGenerator>
    <wcfServices>
      <add ClientInterfaceName = "IBackOffice" 
           ServiceInterfaceFileName = "IBackOfficeService.cs" 
           TargetProjectName ="YumaPos.Client.WCF"
           FaultNamespace ="YumaPos.Shared.API.Faults"
           ApiInterfaceProjectName="YumaPos.Shared.Infrastructure"
           ApiInterfaceProjectFolder = "API"/>
      
      <add ClientInterfaceName = "ITerminal"
           ServiceInterfaceFileName = "ITerminalService.cs" 
           TargetProjectName ="YumaPos.Client.WCF"
           FaultNamespace = "YumaPos.Shared.API.Faults"
           ApiInterfaceProjectName="YumaPos.Shared.Infrastructure"
           ApiInterfaceProjectFolder = "API"/>
      
      <add ClientInterfaceName = "IOnlineService" 
           ServiceInterfaceFileName = "IOnlineService.cs"
           TargetProjectName ="YumaPos.Client.WCF"
           FaultNamespace ="YumaPos.Shared.API.Faults"
           ApiInterfaceProjectName="YumaPos.Shared.Infrastructure"
           ApiInterfaceProjectFolder = "API"/>
    </wcfServices>
...
</configuration>
```

---

<a name="example"></a> 
## Примеры

    TODO пример

---

Developer of generation: [Denis Evseev](https://github.com/Denis-Evseev), [Anton Smirnov](https://github.com/AntonSmirnovYumasoft)

