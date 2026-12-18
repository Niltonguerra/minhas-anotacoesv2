---
Date: 2026-12-17
tags:
  - tecnologia/autodidata/udemy/csharp
---
# Resumo da nota:
no máximo 350 caracteres no resumo.
exemplo de tamanho:
Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged.

# Tópicos:

comando para criar o sumário automaticamente: 
table of contents: Create table of contents


# Explicação dos tópicos:
No C#, o **namespace** (espaço de nomes) tem duas funções principais: **organizar o código** e **evitar conflitos de nomes**.

Ele funciona de forma semelhante às pastas em um sistema operacional, agrupando classes, interfaces, structs, enums e delegates relacionados sob um único rótulo lógico.

## 1. Prevenir conflitos de nomes

Em projetos grandes ou quando você usa bibliotecas externas, é comum existirem duas classes com o mesmo nome (por exemplo, `Logger`, `Config`, ou `Usuario`). O namespace permite que ambas coexistam no mesmo projeto, desde que estejam em espaços diferentes.

C#

```csharp
namespace Empresa.Vendas
{
    public class Cliente { /* ... */ }
}

namespace Empresa.Suporte
{
    public class Cliente { /* ... */ }
}
```

Se você precisar usar as duas no mesmo arquivo, basta referenciá-las pelo nome completo (`Empresa.Vendas.Cliente` e `Empresa.Suporte.Cliente`).

## 2. Organização lógica e legibilidade

Ele divide o código por funcionalidade, camada ou módulo (por exemplo, `MeuProjeto.Models`, `MeuProjeto.Services`, `MeuProjeto.Controllers`). Isso facilita a navegação, a manutenção e ajuda outros desenvolvedores a entenderem a arquitetura do sistema rapidamente.

## Como usar na prática

Para acessar tipos que estão em outro namespace sem precisar digitar o caminho completo todas as vezes, utiliza-se a diretiva `using` no topo do arquivo:

```csharp
using System; // Importa classes básicas como Console
using Empresa.Vendas; // Importa o namespace criado acima

namespace MeuPrograma
{
    class Program
    {
        static void Main()
        {
            Cliente c = new Cliente(); // Referencia Empresa.Vendas.Cliente
            Console.WriteLine("Cliente criado.");
        }
    }
}
```

_(Nota: A partir do C# 10, também é possível declarar um **file-scoped namespace** usando ponto e vírgula — `namespace MeuPrograma;` — no topo do arquivo, o que reduz um nível de indentação no código.)_