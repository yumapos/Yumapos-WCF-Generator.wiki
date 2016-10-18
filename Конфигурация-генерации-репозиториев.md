Код генерации это [T4 генератор](https://github.com/yumapos/YumaPos-Server-WCF/wiki/T4-Repository-Generation) переработанный на Roslyn.

---

Для генерации базового варианта репозитория необходимо указать атрибутами:
* **[DataAccess]** DO класс
* **[Key]** поля являющиеся PK

Результатом генерации является создание файла с расширением **_.g.cs_** содержащего код класса репозитория с реализацией следующих методов:

* GetAll
* GetBy[атрибут Key или FilterKey]
* Insert
* UpdateBy[атрибут Key или FilterKey]
* RemoveBy[атрибут Key или FilterKey]

Для генерации репозитория c использованием дополнительной таблицы с версиями необходимо также указать атрибутами:
* **[VersionKey]** поле которое является "VersionId"

Результатом генерации является создание 3-х файлов с расширением **_.g.cs_** : 
*  [DOName]ServiceRepository.g.cs
*  [DOName]CachRepository.g.cs
*  [DOName]VersionRepository.g.cs