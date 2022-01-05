## 1. Setup your project
If you use Visual Studio 2022 choose: home -> new Project -> class library (.NET 6)
Than Dependencies -> Add Project Reference -> and add ``ILeoConsole.dll`` which can be found in your LeoConsole installation folder`.

If your not using Visual Studio, just make sure that u attach ``ILeoConsole.dll`` to your project

## 2. The Plugin class
```c#
// ExamplePlugin.cs

using ILeoConsole;
using ILeoConsole.Plugin;
using ILeoConsole.Core;

namespace LeoConsole_ExamplePlugin
{
    public class ExamplePlugin : IPlugin
    {
        public string Name { get { return "ExamplePlugin"; } }

        public string Explanation { get { return "Example Plugin"; } }

        private IData _data;
        public IData data { get { return _data; } set { _data = value; } }

        private List<ICommand> _Commands;
        public List<ICommand> Commands { get { return _Commands; } set { _Commands = value; } }

        public void PluginMain()
        {
            // Add Data

            _data = new ConsoleData();


            // Add Commands

            _Commands = new List<ICommand>();
            _Commands.Add(new randomNumber());
        }
    }
}
```

* Name -> the name of your plugin
* Explanation -> the description of your plugin
* data -> an interface to the data class from LeoConsole
* Commands -> a list of all your custom commands
* PluginMain -> is called when LeoConsole loads your plugin