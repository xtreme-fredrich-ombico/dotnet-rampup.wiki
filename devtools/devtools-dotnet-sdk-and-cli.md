The dotnet cli (Command Line Interface) is a tool for developing .NET applications. For more information, click [here](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x). 

Download and install the [.NET Core SDK](https://www.microsoft.com/net/core#macos), which should provide you the dotnet cli. **Note that OS X 10.12+ is required.**


Once complete, make sure it is accessible by typing:
```bash
which dotnet
```
<details>
  <summary>If not, you may need to link to it:</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/devtools/devtools-dotnet-sdk-and-cli-installation.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/devtools/devtools-dotnet-sdk-and-cli-installation.png" />
  </a>
</details>

####
```
ln -s /usr/local/share/dotnet/dotnet /usr/local/bin
```

or add it to your `PATH`:
```
export PATH=/usr/local/share/dotnet:$PATH
```

**Up next:** [[IntelliJ Rider|devtools-Intellij-Rider]]

#### References
[dotnet on mac: "-bash: dotnet: command not found"](https://github.com/dotnet/cli/issues/4357)
