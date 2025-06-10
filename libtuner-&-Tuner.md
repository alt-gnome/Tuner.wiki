### libtuner
libtuner - is a simple library that provides several build-in widgets with is extended versions of libadwaita widgets. They allows binding with built-in abstract [Tuner.Binding](https://alt-gnome.github.io/Tuner/tuner-1/Tuner.Binding.html).
Current backends for Tuner.Binding are only one:
[Tuner.Setting](https://alt-gnome.github.io/Tuner/tuner-1/Tuner.Setting.html) - provides binding to GSettings. Has build-in default value determination, supports transforms ([Tuner.FlagsTransform](https://alt-gnome.github.io/Tuner/tuner-1/Tuner.FlagsTransform.html), [Tuner.PathTransform](https://alt-gnome.github.io/Tuner/tuner-1/Tuner.PathTransform.html), [Tuner.ValueTransform](https://alt-gnome.github.io/Tuner/tuner-1/Tuner.ValueTransform.html))
Library allows to build libpeas plugins with build-in [Tuner.Addin](https://alt-gnome.github.io/Tuner/tuner-1/Tuner.Addin.html) which allows to create new pages and append content to existing pages.

### Tuner
Tuner - is app that uses libtuner and relies on build-in Tuner.Addin class for creating own UI. App UI build from sidebar and main content page. Sidebar rows can open page content directly or open new page in sidebar with custom content or list of rows provided by page.