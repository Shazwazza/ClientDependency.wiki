![ClientDependency Framework](http://shazwazza.com/Content/Downloads/ClientDependencyLogo.png)

# Quick start

To get started quickly, install CDF via Nuget. If you are using MVC be sure to install the MVC package as well.

	PM> Install-Package ClientDependency

	PM> Install-Package ClientDependency-Mvc

## MVC

Make your view dependent on any CSS/JavaScript file:

```aspx-cs
@Html.RequiresCss("~/Css/ColorScheme.css")
```

```aspx-cs
@Html.RequiresJs("~/Js/jquery.js")
```

Make your view dependent on an entire CSS/JavaScript folder:

```aspx-cs
@Html.RequiresCssFolder("~/Css/Widgets/")
```

```aspx-cs
@Html.RequiresJsFolder("~/Js/Controls/")
```

Support for chaining calls to any CDF HtmlHelper method

```aspx-cs
@Html.RequiresJs("~/Js/jquery.js")
	 .RequiresJs("~/Js/jquery.validation.js")
	 .RequiresJs("~/Js/myLib.js")
```

## Webforms

Make your page/control dependent on any CSS/JavaScript file:

```aspx-cs
<CD:CssInclude runat="server" FilePath="~/CSS/ColorScheme.css" /> 
```

```aspx-cs
<CD:JsInclude runat="server" FilePath="~/Js/jquery.js" />
```

Make your page/control dependent on an entire CSS/JavaScript folder:

```aspx-cs
<CD:CssFolderInclude runat="server" FolderVirtualPath="~/Css/Widgets/" /> 
```

```aspx-cs
<CD:JsFolderInclude runat="server" FolderVirtualPath="~/Js/Controls/" />
```

Make your composite controls dependent on any CSS/JavaScript file:

```c#
[ClientDependency(ClientDependencyType.Css, "~/Css/CustomControl.css")] 
public class MyControl : Control { ... }
```

```c#
[ClientDependency(ClientDependencyType.JavaScript, "~/Js/MyControl.js")] 
public class MyControl : Control { ... }
```

## Pre-defined bundles

Creating a pre-defined bundle on application startup. This example creates a bundle in the global.asax:

```c#
public class MyApplication : HttpApplication
{
    protected void Application_Start()
    {        
        CreateBundles();
    }

	public static void CreateBundles()
    {
        BundleManager.CreateCssBundle("MyControl", 
            new CssFile("~/Css/Controls/MyControl/css1.css"),
            new CssFile("~/Css/Controls/MyControl/css2.css"),
            new CssFile("~/Css/Controls/MyControl/css3.css"));

		BundleManager.CreateCssBundle("JQuery", 
            new CssFile("~/Js/jquery.js"),
            new CssFile("~/Js/jquery.validation.js"));
    }
}
```

Referencing a bundle in **MVC**

```aspx-cs
@Html.RequiresCssBundle("MyControl")
```

```aspx-cs
@Html.RequiresJsBundle("JQuery")
```

Referencing a bundle in **Webforms**

*Coming soon...*
