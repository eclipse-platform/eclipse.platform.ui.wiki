While the Eclipse platform is designed to serve as an open tools platform, it is architected so that its components could be used to build just about any client application. The minimal set of plug-ins needed to build a rich client application is collectively known as the Rich Client Platform.

Applications other than IDEs can be built using a subset of the platform. These rich applications are still based on a dynamic plug-in model, and the UI is built using the same toolkits and extension points. The layout and function of the workbench is under fine-grained control of the plug-in developer in this case. 

There is some more content here: https://wiki.eclipse.org/Rich_Client_Platform please help migration and updating anything you find useful

# Registering E4 Model Extensions as a Service using `IModelProcessorContribution`

While one can always use [model xmls](https://wiki.eclipse.org/Eclipse4/RCP/Modeled_UI/Contributing_to_the_Model), there was recently a very handy feature added that allows to [using OSGi services instead](https://eclipse.dev/eclipse/news/4.20/platform_isv.php#register-model-processor).

# Registering Preference Pages using E4

Currently there is no declarative way to register preference pages, see https://github.com/eclipse-platform/eclipse.platform.ui/issues/1917.

Still it is possible to register a page using E4:
* If you build a custom RCP Application you can use for example https://github.com/fipro78/e4-preferences
* If you build an Eclipse IDE plugin you can do the following:

1. Create a [model extension](https://wiki.eclipse.org/Eclipse4/RCP/Modeled_UI/Contributing_to_the_Model) and add a Model Fragment for Application
![grafik](https://github.com/eclipse-platform/eclipse.platform.ui/assets/1331477/5a8ff289-d92e-42e4-b70b-04b03a1d0ffe)
2. In the Addon create a new method that accepts an (optional) `PreferenceManager` this one can then be used to register additional `PreferencePage`s
```
public class E4PreferencesAddon {

	@Inject
	public void setPreferenceManager(@Optional PreferenceManager manager) {
		if (manager != null) {
			PreferencePage page = new PreferencePage() {

				@Override
				protected Control createContents(Composite parent) {
					Label label = new Label(parent, SWT.NONE);
					label.setText("Hello World");
					return label;
				}
			};
			page.setTitle("Hello E4 Preferences");
			page.setDescription("This demonstrate how to contribute a preference page from pure E4 to Eclipse IDE");
			manager.addToRoot(new PreferenceNode("abcd", page));
		}
	}
}
```
