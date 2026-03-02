# Codebase Analysis: htmlbeautifier

## Bugs

### 1. Missing common HTML5 block elements (`lib/htmlbeautifier/html_parser.rb:12-18`)

`HTML_BLOCK_ELEMENTS` is missing several widely-used HTML5 structural elements:

- **`main`** — one of the most commonly used HTML5 elements
- **`nav`** — extremely common navigation element
- **`summary`** — companion to `<details>` (which IS in the list)
- **`dialog`** — HTML dialog element
- **`hgroup`** — heading group

Without these, tags like `<main>` and `<nav>` are treated as generic inline
elements, producing incorrect indentation:

```html
<!-- Current (broken) output -->
<main><div>
    content
  </div></main>

<!-- Expected output -->
<main>
  <div>
    content
  </div>
</main>
```

### 2. Nil value in CLI help text (`bin/htmlbeautifier:34`)

```ruby
options = {indent: "  "}
# ...
"Set number of spaces per indent (default #{options[:tab_stops]})"
```

`options[:tab_stops]` is never set, so the help message displays
`"default "` (with nil interpolated as empty string).

### 3. Temp file not cleaned up on error (`bin/htmlbeautifier:96-100`)

```ruby
temppath = "#{path}.tmp"
File.open(temppath, "w") do |file|
  beautify path, input, file, options  # can raise with stop_on_errors
end
FileUtils.mv temppath, path
```

If `beautify` raises an exception (e.g. with `--stop-on-errors` on malformed
input), the `.tmp` file is left on disk with no `ensure` block to clean it up.

### 4. Gemspec references `test/` but tests are in `spec/` (`htmlbeautifier.gemspec:13`)

```ruby
s.files = %w(Rakefile README.md) + Dir.glob("{bin,test,lib}/**/*")
```

The project uses RSpec with tests in `spec/`, not `test/`. The `test` directory
doesn't exist. This is leftover from a test framework migration.

### 5. Dead `hr` entry in `HTML_BLOCK_ELEMENTS` (`lib/htmlbeautifier/html_parser.rb:15`)

`hr` appears in both `HTML_VOID_ELEMENTS` (line 9) and `HTML_BLOCK_ELEMENTS`
(line 15). Because the void element pattern is checked first in the MAPPINGS
array, `<hr>` always matches as a void/standalone element. The `hr` entry in
`HTML_BLOCK_ELEMENTS` is unreachable dead code.

## Minor Issues

### 6. Misleading parameter names in CLI (`bin/htmlbeautifier:53-54, 66-67`)

Boolean flags `--stop-on-errors` and `--lint-only` use `|num|` as their block
parameter name. Functionally correct but confusing — should be `|val|` or
`|flag|`.

### 7. `respond_to_missing?` missing required parameter (`spec/parser_spec.rb:18-20`)

```ruby
def respond_to_missing?
  true
end
```

Ruby's `respond_to_missing?` requires a `method_name` parameter:

```ruby
def respond_to_missing?(method_name, include_private = false)
  true
end
```

### 8. `foreign_block_indentation` fragile nil chain (`lib/htmlbeautifier/builder.rb:84-86`)

```ruby
def foreign_block_indentation(code)
  code.split(%r{\n}).find { |ln| !ln.strip.empty? }[%r{^\s+}]
end
```

If the first non-empty line has no leading whitespace, the `[]` call returns
`nil`, which is then interpolated into a regex as `%r{^#{nil}}`. This happens
to work as a no-op but is fragile and unclear.

### 9. Unnecessary splat in `new_lines` (`lib/htmlbeautifier/builder.rb:134`)

Uses `*content` splat but always accesses `content.first`. The parser only ever
sends one capture group for this pattern.
