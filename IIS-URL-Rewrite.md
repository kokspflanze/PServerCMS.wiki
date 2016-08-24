### IIS Rewrite.

If you are IIS 7+ user and would like to use URL Rewriting, you have to install URL Rewriting via Server Manager. Later, go to the website location and open web.Config. Since you probably don't have anything special inside it, you may raw copy-paste into your files.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <directoryBrowse enabled="false" />
        <rewrite>
            <rules>
                <rule name="PHP Rewrite" stopProcessing="true">
                    <match url="^(.*)$" />
                    <conditions logicalGrouping="MatchAll">
                        <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
                        <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
                    </conditions>
                    <action type="Rewrite" url="/index.php" />
                </rule>
            </rules>
        </rewrite>
    </system.webServer>
</configuration>
```

In case, you may have some important content here. In this case you have to copy <rewrite></rewrite> and paste it between <system.WebServer> namespace.