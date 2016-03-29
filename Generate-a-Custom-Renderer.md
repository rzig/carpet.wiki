With [Redcarpet](https://github.com/vmg/redcarpet), you can roll your own renderer. To simplify managing custom renderers in your Rails app, Carpet provides a generator for you to use.
***
#### Generate a new renderer
Excecute:
```bash
    rails g carpet your_renderer_name
```
This will generate a file at `app/redcarpet_renderers/your_renderer_name.rb`. In this file, there will be a simple class for you to put your rendering methods. The class name in this file *should not* be changed - it needs to be the camel case version of the file name. To use this renderer for a field in your model, see [this example](https://github.com/railsrocks/carpet/wiki/Examples#render-a-field-in-a-model-with-your-own-redcarpet-renderer).