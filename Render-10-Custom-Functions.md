# Custom Functions

**What this chapter covers** — writing functions of your own so that report expressions can call
them by name, and registering them with a report.

---

## When you need one

The built-in functions cover the ordinary work of a report. You add your own when a report needs
something that belongs to **your business**, not to reporting in general:

- A rule only your organisation has — a discount band, a grading scale, a check digit
- A lookup that is not a table — a code translated through a service, a value from configuration
- Something you already have in C# and do not want to reimplement in an expression

Once registered, a custom function is written exactly like a built-in one:

```
CustomerGrade(TotalSales)
CheckDigit(AccountCode)
```

---

## Reference one assembly only

Your function library references **`BluePrint.Expression` and nothing else**. That assembly holds
the contract and little else, so its shape stays stable across releases — you are not tied to the
rendering engine, and you do not have to rebuild your library every time BluePrint updates.

```xml
<ItemGroup>
  <Reference Include="BluePrint.Expression">
    <HintPath>lib\BluePrint.Expression.dll</HintPath>
  </Reference>
</ItemGroup>
```

---

## Writing one

```csharp
using BluePrint.Expression;
using BluePrint.Expression.Functions;

public sealed class CustomerGradeFunction : IExternalFunction
{
    public string  Name     => "CustomerGrade";
    public int     MinArgs  => 1;
    public int     MaxArgs  => 1;
    public BpType  ReturnType => BpType.String;

    public object? Invoke(IReadOnlyList<object?> args)
    {
        if (args[0] is null) return null;          // no value in, no value out

        decimal total = Convert.ToDecimal(args[0]);

        return total >= 1_000_000m ? "Platinum"
             : total >=   250_000m ? "Gold"
             : total >=    50_000m ? "Silver"
             :                       "Standard";
    }
}
```

| Member | What it is for |
|---|---|
| `Name` | The name used in expressions. Matched without regard to case |
| `MinArgs` · `MaxArgs` | How many arguments are allowed. `-1` for no upper limit |
| `ReturnType` | The type you return when you return anything. Use `BpType.Null` if it varies or you do not know |
| `Invoke` | The work. Arguments are already evaluated, and numbered from **0** |

### Four rules that matter

1. **Arguments are numbered from 0** in `Invoke`, even though positions in text functions such as
   `Mid` are numbered from 1. They are different things.

2. **Any argument can be missing.** Check for it. The convention every built-in function follows is
   *no value in, no value out* — returning `null` when any argument is `null` keeps yours consistent
   with the rest of the language, and stops surprising blanks appearing further down a calculation.

3. **Returning `null` is fine.** It prints as a blank and behaves like any other missing value.

4. **Throwing is survivable but wasteful.** An exception is caught, and that row gets a placeholder
   rather than bringing the report down. Prefer returning `null` for "cannot answer" and save
   exceptions for genuine faults.

### Money

If your function handles money, work in `decimal` throughout. Converting to a floating-point number
part way through introduces rounding errors that show up as totals being out by a cent, which is
tedious to trace back later.

---

## Registering

```csharp
using BluePrint.Expression.Functions;

var registry = new ExternalFunctionRegistry()
    .Register(new CustomerGradeFunction())
    .Register(new CheckDigitFunction());

report.RegisterFunctions(registry);
```

`Register` returns the registry, so calls chain. Registering the same name twice keeps the last one.

**Register before rendering or exporting.** A function registered afterwards has no effect on a
report already produced.

### For a whole application at once

```csharp
ExternalFunctions.Default = registry;      // once, at startup
```

Every report then sees them without each call site having to remember. A report that also calls
`RegisterFunctions` uses what it was given instead.

---

## Packaging a library of functions

If you ship your functions as their own assembly, give it an entry point so that a host can load it
without knowing what is inside:

```csharp
using BluePrint.Expression.Functions;

public sealed class MyFunctionModule : IExternalFunctionModule
{
    public void Register(ExternalFunctionRegistry registry)
    {
        registry.Register(new CustomerGradeFunction())
                .Register(new CheckDigitFunction());
    }
}
```

The class needs a public constructor that takes no arguments, because it is created for you. The
module decides what to register, so you can add functions to your library without every host having
to change.

---

## A complete example

```csharp
using System;
using System.Collections.Generic;
using BluePrint.Expression;
using BluePrint.Expression.Functions;
using BluePrint.Render;
using BluePrint.Render.Data;

public sealed class CustomerGradeFunction : IExternalFunction
{
    public string Name       => "CustomerGrade";
    public int    MinArgs    => 1;
    public int    MaxArgs    => 1;
    public BpType ReturnType => BpType.String;

    public object? Invoke(IReadOnlyList<object?> args)
    {
        if (args[0] is null) return null;

        decimal total = Convert.ToDecimal(args[0]);

        return total >= 1_000_000m ? "Platinum"
             : total >=   250_000m ? "Gold"
             : total >=    50_000m ? "Silver"
             :                       "Standard";
    }
}

public sealed class CheckDigitFunction : IExternalFunction
{
    public string Name       => "CheckDigit";
    public int    MinArgs    => 1;
    public int    MaxArgs    => 1;
    public BpType ReturnType => BpType.Int;

    public object? Invoke(IReadOnlyList<object?> args)
    {
        if (args[0] is null) return null;

        string code = args[0]!.ToString()!;
        int sum = 0;
        foreach (char c in code)
            if (char.IsDigit(c)) sum += c - '0';

        return (long)(sum % 10);
    }
}

class Program
{
    static void Main()
    {
        var registry = new ExternalFunctionRegistry()
            .Register(new CustomerGradeFunction())
            .Register(new CheckDigitFunction());

        var report = BluePrintDocument.Load(@"reports\CustomerList.bpt");
        report.RegisterFunctions(registry);

        report.SetData(LoadCustomers());
        report.ExportToPdf(@"out\CustomerList.pdf");

        Console.WriteLine("written");
    }

    static System.Data.DataTable LoadCustomers() => new();
}
```

The template can now contain `CustomerGrade(TotalSales)` in any computed element.

---

**See also** — [Expressions at Run Time](Render-09-Expressions-At-Runtime) ·
[Built-In Function Reference](Reference-04-Built-In-Functions)
