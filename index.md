---
layout: default
---

# PetitParser

PetitParser is a library for writing composable, type-safe parsers.

Grammars are written as regular objects in your programming language, without external code generators or separate grammar files. Small parsers combine into larger ones, from simple data formats to full programming languages.

<div class="callout-box">
  <p><strong>Try PetitParser in your browser.</strong> Test grammars, inspect syntax trees, and run interactive examples.</p>
  <a href="https://petitparser.github.io/examples/index.html" class="btn-cta">Interactive Examples &rarr;</a>
</div>

- **Composable**: Combine small parsers using operators and methods (`&`, `|`, `.optional()`, `.star()`).
- **Type-Safe**: Map parsed text directly into typed objects, syntax trees, and records.
- **Fast**: Optimized character predicates and fast-path parsing keep overhead low.
- **Debuggable**: Step through parsers with a normal debugger, inspect tokens, and trace execution.

## Quick Look

This Dart example parses a key-value pair into a typed record:

```dart
import 'package:petitparser/petitparser.dart';

void main() {
  final key = letter().plus().flatten();
  final value = digit().plus().flatten().map(int.parse);
  final entry = key.trim().skip(after: char('=')).then(value.trim());

  final result = entry.parse('port = 8080');
  print(result.value); // ('port', 8080)
}
```

## PetitParser Tools

[PetitParser Tools](https://github.com/petitparser/dart-petitparser-tools) provides static analysis, diagrams, a debugger, a grammar importer, and an MCP server for your IDE. It works directly on your grammar source files.

<div class="tools-grid">
  <figure class="tool-card">
    <a class="tool-card-media" href="assets/images/tools/railroad.png" target="_blank" rel="noopener">
      <img src="assets/images/tools/railroad.png" alt="Railroad diagram of a JSON grammar" width="1600" height="1000" loading="lazy">
    </a>
    <figcaption><strong>Railroad Diagrams</strong>Syntax diagrams linked to your code, with SVG export.</figcaption>
  </figure>
  <figure class="tool-card">
    <a class="tool-card-media" href="assets/images/tools/dependencies.png" target="_blank" rel="noopener">
      <img src="assets/images/tools/dependencies.png" alt="Dependency graph of a JSON grammar highlighting cycles" width="1600" height="1000" loading="lazy">
    </a>
    <figcaption><strong>Dependency Graphs</strong>Call graphs with cycle highlighting and SVG, DOT, and Mermaid export.</figcaption>
  </figure>
  <figure class="tool-card">
    <a class="tool-card-media" href="assets/images/tools/run-live-tree.png" target="_blank" rel="noopener">
      <img src="assets/images/tools/run-live-tree.png" alt="Run panel showing a parsed XML element tree" width="1600" height="1000" loading="lazy">
    </a>
    <figcaption><strong>Run Panel</strong>Run parsers on sample input with result trees, traces, and profiles.</figcaption>
  </figure>
  <figure class="tool-card">
    <a class="tool-card-media" href="assets/images/tools/run-debug.png" target="_blank" rel="noopener">
      <img src="assets/images/tools/run-debug.png" alt="Debugger showing parse progress and call stack" width="1600" height="1000" loading="lazy">
    </a>
    <figcaption><strong>Time-Travel Debugger</strong>Step through parser calls, backtrack hotspots, and call stacks.</figcaption>
  </figure>
</div>

- **Static Analysis**: Warnings and lints for left recursion, nullable loops, and shadowed choices, with quick fixes and refactorings.
- **Visualizers & Inspector**: Railroad diagrams, dependency graphs, inline CodeLens actions, and a parser inspector for `FIRST` and `FOLLOW` sets.
- **Grammar Importer**: Import ANTLR4, ABNF, Yacc/Bison, and Tree-sitter grammars into PetitParser.
- **MCP Server**: Exposes parser discovery, inspection, graphs, execution, and grammar import to AI agents.

<div class="tools-actions">
  <a href="https://marketplace.visualstudio.com/items?itemName=lukas-renggli.petitparser-tools" class="btn-cta" target="_blank" rel="noopener">Install in VS Code &rarr;</a>
  <a href="https://github.com/petitparser/dart-petitparser-tools" class="btn-cta btn-cta-secondary" target="_blank" rel="noopener">Documentation &amp; Setup</a>
</div>

<p class="tools-note">Available for Dart as a VS Code extension, analyzer plugin, CLI, and MCP server.</p>

## Supported Languages

PetitParser is available in several programming languages:

<ul class="language-list">
  <li><a href="https://github.com/RichoM/dotnet.PetitParser">C#</a></li>
  <li><a href="https://github.com/RichoM/clj-petitparser">Clojure</a></li>
  <li><a href="https://github.com/petitparser/dart-petitparser">Dart</a></li>
  <li><a href="https://github.com/petitparser/java-petitparser">Java</a></li>
  <li><a href="https://github.com/petitparser/kotlin-petitparser">Kotlin</a></li>
  <li><a href="https://github.com/mindplay-dk/petitparserphp">PHP</a></li>
  <li><a href="https://github.com/profMagija/py-petitparser">Python</a></li>
  <li><a href="https://github.com/toddobryan/rust-petitparser">Rust</a></li>
  <li><a href="https://www.lukas-renggli.ch/smalltalk/helvetia/petitparser">Smalltalk</a></li>
  <li><a href="https://github.com/philipparndt/swift-petitparser">Swift</a></li>
  <li><a href="https://github.com/mindplay-dk/petitparser-ts">TypeScript</a></li>
</ul>

## Background & Theory

PetitParser builds on several parsing concepts:

- **[Scannerless Parsing](https://en.wikipedia.org/wiki/Scannerless_parsing)**: Lexing and parsing happen in a single phase, without a separate lexer.
- **[Parser Combinators](https://en.wikipedia.org/wiki/Parser_combinator)**: Complex grammars are built by combining small parser functions.
- **[Parsing Expression Grammars (PEG)](https://en.wikipedia.org/wiki/Parsing_expression_grammar)**: Ordered choices avoid grammar ambiguity.
- **[Packrat Parsing](https://en.wikipedia.org/wiki/Packrat_parser)**: Memoization gives linear parse time when needed.
- **Dynamic Reconfiguration**: Parsers are regular runtime objects that can be inspected, extended, or rewritten.

PetitParser was created by **[Lukas Renggli](https://www.lukas-renggli.ch/)** as part of his work on the [Helvetia Language Workbench](https://www.lukas-renggli.ch/smalltalk/helvetia) at the University of Bern.

## Resources

- [PetitParser on GitHub](https://github.com/petitparser)
- [PetitParser Tools](https://github.com/petitparser/dart-petitparser-tools) ([VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=lukas-renggli.petitparser-tools))
- [Interactive Examples](https://petitparser.github.io/examples/index.html)
- [SCG Research: PetitParser](https://scg.unibe.ch/research/helvetia/petitparser)
- [Helvetia Language Workbench](https://www.lukas-renggli.ch/smalltalk/helvetia)
