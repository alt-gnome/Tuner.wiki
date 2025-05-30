To create plugin you need to extend [Tuner.Addin](https://alt-gnome.github.io/Tuner/tuner-1/Tuner.Addin.html) and in init block add your pages and content addins. Then build it to shared library.  

Example:
```vala
namespace Test {
    public class Addin : Tuner.Addin {

        construct {
            add_from_resource("/org/example/TestAddin/test.ui");
        }
    }
}
```
This will add pages and content addins from `/org/example/TestAddin/test.ui` to Tuner.  

`test.ui`
```blueprint
using Gtk 4.0;
using Tuner 1;

translation-domain "your-translations";

Tuner.PanelPage {
    title: _("Test Page");
    tag: "testtag";
    icon-name: "help-info-symbolic";

    Tuner.Group your_group_tag {
        title: _("Group Title");

        Tuner.Switch {
            title: _("Over Amplification");

            binding: Tuner.Setting {
                schema-id: "org.gnome.desktop.sound";
                schema-key: "allow-volume-above-100-percent";
            };
        }
    }
}
```
Resulting library can be placed to `~/.local/share/tuner/plugins` folder with plugin description file called `<you plugin name>.plugin`  

`test.plugin`
```
[Plugin]
Name=Your name
Module=test
```
Where test should be replaced with your library name without `lib` prefix and `.so`.
In example above test will be exanded to `libtest.so`  

Here you can found template plugins for: [Vala](https://altlinux.space/alt-gnome/TunerBase) [Python](https://altlinux.space/alt-gnome/TunerPython)  

More plugins: [Tweaks](https://altlinux.space/alt-gnome/TunerTweaks) [Panel](https://altlinux.space/alt-gnome/TunerPanel)