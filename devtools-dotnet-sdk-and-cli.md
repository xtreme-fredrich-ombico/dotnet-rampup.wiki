The dotnet cli (Command Line Interface) is a tool for developing .NET applications. For more information, click [here](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x). 

Download and install the [.NET Core SDK](https://www.microsoft.com/net/core#macos), which should provide you the dotnet cli. **Note that OS X 10.12+ is required.**

It can also be installed using `brew`:
```
brew cask install dotnet
```

Once complete, make sure it is accessible by typing:
```bash
which dotnet
```
If not, you may need to add it to your `PATH`:
```
export PATH=/usr/local/share/dotnet:$PATH
```

or link to it:
```
ln -s /usr/local/share/dotnet/dotnet /usr/local/bin
```

#### References
[dotnet on mac: "-bash: dotnet: command not found"](https://github.com/dotnet/cli/issues/4357)