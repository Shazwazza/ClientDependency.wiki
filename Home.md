![ClientDependency Framework](http://shazwazza.com/Content/Downloads/ClientDependencyLogo.png)

# Quick start

To get started quickly, install CDF via Nuget. If you are using MVC be sure to install the MVC package as well.

	PM> Install-Package ClientDependency

	PM> Install-Package ClientDependency-Mvc

## MVC

Make your view dependent on any CSS/JavaScript file:

'''razor
@Html.RequiresCss("~/Css/ColorScheme.css")
'''

## Webforms

## Pre-defined bundles
