Eine Methode um Daten aus der `config.json` zu holen, ist `ConfigurationHelper.cs`

# Aufbau ConfigurationHelper.cs

**Builder()-Methode:**

```C#
public IConfigurationBuilder Builder()
    {
      var builder = new ConfigurationBuilder().SetBasePath(Directory.GetCurrentDirectory()).AddJsonFile("config.json", optional: false);

      return builder;
    }
```

In dieser ist wird unter `.AddJsonFile("config.json", optional: false);` angegeben welche JSON-Datei gemeint ist.

WICHTIG: Die Datei muss unter _Properties > Copy Output Directory = Copy if newer_ stehen!

**Objekt-Methode:**

```C#
public OAuthorization GetOAuthValue()
    {
      IConfiguration config = Builder().Build();

      var result = config.GetSection("OAuth").Get<OAuthorization>();

      return result;
    }
```

In dieser wird Angegeben in welches Objekt der Inhalt aus der JSON Datei geschrieben wird

**Objekte mit Properties:**

```C#
class OAuthorization
  {
    public string Token { get; set; }
  }
```

Für jeden "Sektor" in der JSON-Datei müssen Properties angelegt werden. Hier wird für jeden Wert eine Propertie angelegt. Die Klasse wird so wie der Sektor in der JSON-Datei genannt.

Falls der "Sektor" nur einen einzigen Wert hält und keine "Sub-Sektoren" geplant sind, kann auch die Methode (Reiter: "Objekt-Methode:") so umgeschrieben werden, dass ein einzelner Datentyp zurückgegeben wird (Bsp.: string, int). Es muss nicht für einzelne Werte eine ganze Klasse erstellt werden. Bedeutet, die Klasse mit den Properties entfällt in diesem Fall.

# Daten aus den Properties auslesen

Um Werte aus den Properties auszulesen muss zuerst eine Instanz des ConfigurationHelpers erstellt werden

`ConfigurationHelper configurationHelper = new ConfigurationHelper();`

mit dieser kann man dann die Methode wählen von denen man die Werte haben möchte.

`configurationHelper.GetOAuthValue();`

Alternativ kann man auch nur einen einzigen Wert ansprechen. Dies geht mit der Propertie nachdem man die Methode angesprochen hat.

`configurationHelper.GetOAuthValue().Token;`

