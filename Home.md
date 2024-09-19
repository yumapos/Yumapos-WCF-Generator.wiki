При проблемах с запуском генератора скачать студию версии ниже 17.11
Для скачивания можно воспользоваться командой запуска инсталлятора (его можно скачать последней версии) 
```
visualstudiosetup.exe --channelUri https://aka.ms/vs/17/release.LTSC.17.8/channel
```



WCF-Generator.exe - конфигурируемый через файл настроек генератор кода, выполняющий следующие виды генерации:

* [WCF (Service references)](https://github.com/yumapos/Yumapos-WCF-Generator/wiki/Генерация-WCF-клиента) - генерация клиента для WCF-сервиса
* [Repository](https://github.com/yumapos/Yumapos-WCF-Generator/wiki/Генерация-репозиториев) - генерация репозиториев DO объектов и объектов RowMapper
* [Serialize](https://github.com/yumapos/Yumapos-WCF-Generator/wiki/Генерация-сереализации)
* [Decorator class](https://github.com/yumapos/Yumapos-WCF-Generator/wiki/Генерация-классов-декораторов) - генерация классов декораторов
* [Mapping extensions](https://github.com/yumapos/Yumapos-WCF-Generator/wiki/Генерация-методов-маппинга-моделей) - генераци маппинга моделей


[Добавление новой генерилки](https://github.com/yumapos/Yumapos-WCF-Generator/wiki/Расширение-генератора)

WCF-Generator.exe запускается с одним параметром - путь к файлу конфигурации (app.config). Путь может быть относительным. Пример запуска через bat-файл:
```
..\..\Submodule.YumaPos.WcfGenerator\WCF-Generator.exe  ..\..\WCF-Generator.exe.config
```

Каждый тип генерации настраивается через свою секцию в кофигурации

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
...
<configSections>
    <!-- Cofiguration of generation  wcf client-->
    <section name="wcfClientGenerator" 
             type="WCFGenerator.WcfClientGeneration.Configuration.WcfClientGenerator, WCF-Generator" 
             allowLocation="false" 
             allowDefinition="Everywhere" />
    <!-- Cofiguration of generation repositories-->
    <section name="repositoryGenerator" 
             type="WCFGenerator.RepositoriesGeneration.Configuration.RepositoryGenerator, WCF-Generator" 
             allowLocation="false" 
             allowDefinition="Everywhere" />
    <!-- Cofiguration of generation serialize-->
    <section name="serialize" 
             type="WCFGenerator.SerializeGeneration.Configuration.SerializeConfiguration, WCF-Generator" />
    <!-- Cofiguration of generation decorators-->
    <section name="decoratorGenerator" type="WCFGenerator.DecoratorGeneration.Configuration.DecoratorGenerator, WCF-Generator" />
  </configSections>
...
</configuration>
```

Общая для всех генераторов настройка - путь к решению, относительный (относительно расположения файла конфигурации) и можно указывать полный путь

```xml
<appSettings>
    <add key="SolutionPath" value="YumaPos.Server.WCF.sln" />
  </appSettings>
```

---

Developers: [Denis Evseev](https://github.com/Denis-Evseev), [Anton Smirnov](https://github.com/AntonSmirnovYumasoft), [Anton Suhorukov](https://github.com/antonioxxl)