---
title: mesheryctl-design-lint
display_title: false
command: design
subcommand: lint
categories: [mesheryctl-design]
aliases:
- /reference/references/mesheryctl/design/lint/
---

# mesheryctl design lint

Check a design file for problems without a Meshery Server

## Synopsis

Check a design file for problems before applying it. The checks run offline and
need no Meshery Server:

  - every $(#ref...) value resolves, as the server resolves them before it validates
  - each component has an id, a kind and a model, and no two components share an id
  - a component's configuration matches the schema embedded in the design
  - every relationship selector id names a component in the design
  - no two components of the same kind share a name (warning)

Components that embed no schema are counted and skipped by the schema check.
The command exits 1 when any error is found, and also on warnings with --strict.
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design lint [file] [flags]

</div>
</div>
</pre> 

## Examples

Lint a design file
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design lint design.yaml

</div>
</div>
</pre> 

Print the findings as JSON, for CI
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design lint design.yaml --output-format json

</div>
</div>
</pre> 

Fail on warnings too
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design lint design.yaml --strict

</div>
</div>
</pre> 

## Options

<pre class='codeblock-pre'>
<div class='codeblock'>
  -h, --help                   help for lint
  -o, --output-format string   (optional) format to display in [text|json] (default "text")
      --strict                 (optional) exit 1 on warnings too

</div>
</pre>

## Options inherited from parent commands

<pre class='codeblock-pre'>
<div class='codeblock'>
      --config string   path to config file (default "~/.meshery/config.yaml")
  -t, --token string    Path to token file default from current context
  -v, --verbose         verbose output

</div>
</pre>

## See Also

Go back to [command reference index]({{< ref "reference/mesheryctl/_index.md" >}}), if you want to add content manually to the CLI documentation, please refer to the [instruction]({{< ref "project/contributing/cli/cli.md#documenting" >}}) for guidance.
