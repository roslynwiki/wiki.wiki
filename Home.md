Welcome to the Roslyn Wiki!

Jon Skeet asked for this at CodeMash, and so it was born.  Let the content begin.

# Installation / Getting Started gotchas

- When creating a new diagnostic project, make sure you pick .NET 4.5 for a target framework version. If you use a higher version number, you may find there are missing PCL MSBuild targets.

- Your code diagnostics will only show up for open files by default. You can fix this by checking the option in Tools / Options / Text Editor / C# / Advanced / Show diagnostics for closed files. [Stack Overflow question](http://stackoverflow.com/questions/27365841)

# API gotchas

- Symbol analyzers don't fire for all symbols. As far as I (Jon) know, this depends on whether or not the symbol type would appear in the tree of declared symbols. So for example, the analyzer will be fired on type declarations but not parameter declarations. It's unclear whether or not that will continue to be the case.

- Diagnostics reported by a `RegisterCompilationEndedAnalyzer` which have locations in method bodies aren't reported in the first VS2015 preview, and the analyzer won't always fire either. Apparently both of these issues will be fixed in a later release. (See [Stack Overflow](http://stackoverflow.com/questions/27365841) for details.)

- A `FieldDeclarationSyntax` doesn't declare *a* field - it can declare *multiple* fields (e.g. `int x, y;`). To fetch the symbol for each field, iterate over `syntaxNode.Declaration.Variables`. [Stack Overflow](http://stackoverflow.com/questions/27848576)