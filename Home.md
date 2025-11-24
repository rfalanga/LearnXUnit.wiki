# Welcome to the LearnXUnit wiki!

The need to expose the methods in the Program.cs file, in the LearnXUnit, has vexed me for a long time. Finally, going back to a [question I posted on Stack Overflow](https://stackoverflow.com/questions/70645272/is-there-a-way-to-unit-test-top-level-statements-in-c) I came across the answer. I had to put this XML into the Program.cs file of LearnXUnit project:

```xml
<ItemGroup>
    <ProjectReference Include="..\LearnXUnit.Tests\LearnXUnit.Tests.csproj" />
</ItemGroup>
```
