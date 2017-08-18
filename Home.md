Requirements

Overall is your basic 3-tier architecture:
Web Tier – Mixture of ASP.NET (with VB.NET) and ASP.NET MVC 3 (C# -- is moving to MVC 5 next month)
App Tier – Mixture of C# and VB.NET code – mixture of ASMX and WCF calls (uses a request/response abstraction over WCF called Agatha)
DB Tier – Lots and lots of generated stored procedures. Lots and lots of custom stored procedures

BGCDirect API (reseller API) – ASMX wrappers around VB.NET and C# code

Lots of Console Apps written in C# and VB.NET

Various other WCF/ASMX support/fulfillment web services

Technologies:
ASP.NET
ASP.NET MVC
WCF (via Agatha)
NHibernate (with FluentNHibernate and Linq2NHibernate)
Note: NHibernate is the main ORM but there’s also some direct calls as well as some old codesmith generated stuff and occasionally Dapper in some tertiary apps.
NServiceBus (v2 moving to v6 next month)
StructureMap (v2 moving to Autofac v4 next month)

Web:
DurandalJS (similar to Angular but uses KnockoutJS, was the predecessor to Aurelia)
SASS

Browsers supported:
Internet Explorer (latest)
Edge
Chrome
Firefox
Safari (latest MacOS, not Windows)
