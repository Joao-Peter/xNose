# Atualização do xNose para o .NET 11

Este documento descreve as alterações feitas para migrar a solução xNose para o .NET 11 (SDK 11.0.100). As alterações estão na branch `upgrade-dotnet11`.

## Resumo

| Projeto | Antes | Depois | Papel |
|---|---|---|---|
| `xNose.Core` | net7.0 | **net11.0** | Aplicação de console que carrega soluções via MSBuildWorkspace |
| `xNose` | net6.0 | **netstandard2.0** | Analisadores Roslyn |
| `xNose.CodeFixes` | net6.0 | **netstandard2.0** | Code fixes Roslyn |
| `xNose.Package` | net6.0 | **netstandard2.0** | Empacotamento NuGet dos analisadores |
| `xNose.Vsix` | net6.0 | **netstandard2.0** | Extensão do Visual Studio |
| `xNose.Test` | net6.0 | **net11.0** | Testes dos analisadores |
| `xNose.Example.Test` | net6.0 | **net11.0** | Testes de exemplo (entrada para a detecção de test smells) |

### Por que os analisadores não foram para o .NET 11?

O Visual Studio e o compilador (`csc`) carregam analisadores em runtimes que não conseguem carregar assemblies `net11.0`. O alvo recomendado para analisadores Roslyn é `netstandard2.0`. Além disso, o `xNose.Vsix.csproj` já forçava `TargetFramework=netstandard2.0` nas referências de projeto, o que era inconsistente com o `net6.0` anterior. Essa mudança corrige essa inconsistência.

## Pacotes NuGet atualizados

### `xNose.Core`

| Pacote | Antes | Depois |
|---|---|---|
| `Microsoft.Build.Locator` | 1.5.5 | 1.11.2 |
| `Microsoft.CodeAnalysis.Analyzers` | 3.3.4 | 5.12.0 |
| `Microsoft.CodeAnalysis.CSharp.Workspaces` | 4.5.0 | 5.12.0 |
| `Microsoft.CodeAnalysis.VisualBasic.Workspaces` | 4.5.0 | 5.12.0 |
| `Microsoft.CodeAnalysis.Workspaces.MSBuild` | 4.5.0 | 5.12.0 |
| `F23.StringSimilarity` | 5.1.0 | 7.0.1 |
| `Newtonsoft.Json` | 13.0.2 | 13.0.4 |
| `Microsoft.Build.Framework` | — | 18.7.1 (novo, `ExcludeAssets="runtime"`) |
| `Microsoft.NET.StringTools` | — | 18.7.1 (novo, `ExcludeAssets="runtime"`) |

O Roslyn 4.5 carregava o MSBuild dentro do próprio processo. O MSBuild do SDK 11 é muito mais novo do que aquele para o qual o Roslyn 4.5 foi compilado, o que poderia causar falhas ao carregar projetos. As versões recentes do Roslyn executam o MSBuild em um processo separado (*build host*), o que evita esse problema.

As referências explícitas a `Microsoft.Build.Framework` e `Microsoft.NET.StringTools` são exigidas pelo novo `Microsoft.Build.Locator` (erro `MSBL001`). Elas chegam como dependências transitivas do `Workspaces.MSBuild`, mas os assemblies do MSBuild **não** devem ser copiados para a saída da aplicação. Eles precisam vir do SDK localizado em tempo de execução.

### `xNose.Test`

| Pacote | Antes | Depois |
|---|---|---|
| `Microsoft.NET.Test.Sdk` | 17.5.0 | 18.12.0 |
| `MSTest.TestAdapter` / `MSTest.TestFramework` | 3.0.2 | 4.5.3 |
| `Microsoft.CodeAnalysis` | 4.5.0 | 5.12.0 |
| `Microsoft.CodeAnalysis.*.Testing.MSTest` (6 pacotes) | 1.1.1 | substituídos por `Microsoft.CodeAnalysis.*.Testing` 1.1.4 |
| `System.Security.Cryptography.Pkcs` | — (transitivo 9.0.6) | 11.0.0 (novo) |

Os pacotes `*.Testing.MSTest` estão obsoletos. Os pacotes neutros `*.Testing` usam o `DefaultVerifier` em vez do `MSTestVerifier`. A referência explícita ao `System.Security.Cryptography.Pkcs` substitui uma versão transitiva com vulnerabilidades conhecidas (GHSA-2fmv-rv2c-59x7 e GHSA-846f-f764-76mx).

### `xNose.Example.Test`

| Pacote | Antes | Depois |
|---|---|---|
| `Microsoft.NET.Test.Sdk` | 17.5.0 | 18.12.0 |
| `xunit` | 2.4.2 | 2.9.3 |
| `xunit.runner.visualstudio` | 2.4.5 | 3.1.5 |
| `coverlet.collector` | 3.2.0 | 10.1.1 |
| `Shouldly` | 4.1.0 | 4.3.0 |

### `xNose.Vsix`

| Pacote | Antes | Depois |
|---|---|---|
| `Microsoft.VSSDK.BuildTools` | 17.5.4065 | 18.12.1606 |

### Mantidos sem alteração

- `Microsoft.CodeAnalysis.Metrics` permaneceu na versão 3.3.4 em todos os projetos.
- Os projetos de analisadores (`xNose` e `xNose.CodeFixes`) continuam usando Roslyn 4.5.0, para manter compatibilidade com compiladores mais antigos.

## Alterações no código

### `xNose.Test/Verifiers/*.cs`

- `MSTestVerifier` substituído por `DefaultVerifier`.
- `using Microsoft.CodeAnalysis.Testing.Verifiers;` substituído por `using Microsoft.CodeAnalysis.Testing;`.

### `xNose.Core/Program.cs`

- **Seleção do MSBuild:** no `net7.0`, o `MSBuildLocator` só encontrava o SDK 7 e o selecionava automaticamente. No `net11.0`, os SDKs 7, 8 e 11 são compatíveis, e a aplicação passava a pedir uma escolha interativa em toda execução. Agora a instância mais recente é escolhida automaticamente:

  ```csharp
  var instance = visualStudioInstances
      .OrderByDescending(i => i.Version)
      .First();
  ```

- **API obsoleta:** o evento `Workspace.WorkspaceFailed` foi substituído por `RegisterWorkspaceFailedHandler`:

  ```csharp
  using var failedHandler = workspace.RegisterWorkspaceFailedHandler(e => Console.WriteLine(e.Diagnostic.Message));
  ```

### `xNose.Core/FileReader/JsonFileReader.cs`

O arquivo `results.json` usa as chaves `"Name"` e `"Path"`, mas a classe `Result` espera `"name"` e `"path"`. Como o `System.Text.Json` diferencia maiúsculas de minúsculas, `Path` era lido como `null` e a aplicação falhava com `NullReferenceException` em `GetReportPaths`. Esse erro já existia antes da migração. A leitura agora ignora maiúsculas e minúsculas:

```csharp
var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };
return JsonSerializer.Deserialize<List<Result>>(jsonContent, options);
```

### `xNose.CodeFixes/xNoseCodeFixProvider.cs`

A sobrecarga obsoleta de `Renamer.RenameSymbolAsync` (que recebia um `OptionSet`) foi substituída pela que recebe `SymbolRenameOptions`:

```csharp
var newSolution = await Renamer.RenameSymbolAsync(originalSolution, typeSymbol, new SymbolRenameOptions(), newName, cancellationToken).ConfigureAwait(false);
```

## Configuração

- **`global.json` (novo):** fixa o SDK 11.0.100 com `rollForward: latestFeature`, garantindo builds reproduzíveis.
- **`xNose/xNose.csproj`:** adicionada a propriedade `<EnforceExtendedAnalyzerRules>true</EnforceExtendedAnalyzerRules>`, recomendada para projetos de analisadores (aviso RS1036).

## Resultados da verificação

- **Build (`dotnet build xNose.sln`):** 0 erros e 1 aviso (RS2008, rastreamento de versões do analisador, apenas estético).
- **`xNose.Test`:** 2 de 2 testes aprovados.
- **`xNose.Example.Test`:** 8 aprovados, 2 com falha (`EagerTest` e `TestMethod`), 1 ignorado. As falhas são intencionais: os testes esperam que `Converter.Method1()` retorne 2, mas ele retorna 0. Esse projeto é a entrada de exemplo para a detecção de test smells, e as falhas não dependem da versão do .NET.
- **Aplicação (`xNose.Core`):** inicia no .NET 11 e localiza o MSBuild em `C:\Program Files\dotnet\sdk\11.0.100`.

## Pendências

- **Execução completa da aplicação:** ainda não foi feita. A execução analisa a solução indicada no `results.json` e grava o arquivo `<solução>_test_smell_reports.json` ao lado dela. Recomenda-se executar e comparar o relatório gerado com um relatório produzido pela versão anterior, já que a troca do Roslyn 4.5 pelo 5.12 pode, em princípio, alterar o carregamento dos projetos ou a detecção dos smells:

  ```
  dotnet run --project xNose.Core/xNose.Core.csproj
  ```

- **Caminho fixo do `results.json`:** o caminho `E:/workstation/xnose-repo-crawler/results.json` continua fixo em `Program.cs` e não funcionará em outras máquinas.
