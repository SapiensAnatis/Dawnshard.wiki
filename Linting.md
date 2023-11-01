The codebase is linted by [CSharpier](https://csharpier.com/) which enforces a consistent formatting style. This is enforced via a CI pipeline which will fail if your code is formatted differently to how CSharpier would format it.

To run CSharpier manually, you can run the following commands in a terminal window from the repository's root directory:

```bash
$ dotnet tool restore
$ dotnet csharpier .
```

Most editors have an extension that can be configured automatically run CSharpier on saving a file:

- [Visual Studio](https://marketplace.visualstudio.com/items?itemName=csharpier.CSharpier)
- [JetBrains Rider](https://plugins.jetbrains.com/plugin/18243-csharpier)
- [VSCode](https://marketplace.visualstudio.com/items?itemName=csharpier.csharpier-vscode)