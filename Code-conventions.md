Здесь будут приведены правила, обязательные к исполнению при написании кода для проекта CyberLife. 

1. Основой данных правил является [соглашение о написании кода на c# от Майкрософт](https://docs.microsoft.com/ru-ru/dotnet/csharp/programming-guide/inside-a-program/coding-conventions).
2. Обязательна разметка классов с помощью #region. Пример разметки: 

`class Sample`

`{`

  `#region fields`

  `#endregion`

  `#region properties`

  `#endregion`

  `#region methods`

  `#endregion`
  
  `#region constructors`

  `#endregion`

`}`

3. Поля класса необходимо инициализировать в конструкторе. Инициализация поля вида 
`private FieldType _fieldName = fieldValue;`
 Недопустима. 

4. Между методами класса должно быть минимум три пустых строки. Между свойствами класса должна быть минимум одна пустая строка. Цель правила - код должен выглядеть красиво и легко читаться. 