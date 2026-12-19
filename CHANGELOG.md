# tree-sitter-c3 Changelog

## 0.13.2
Grammar updates for C3 0.8.7.
- Support `$featdef`
- Support trailing comma for `assert`

## 0.13.1
- Fixed `$feat` parsing

## 0.13.0
Grammar updates for C3 0.8.5.
- Added `excuse_body`
- Removed `faultconst`

## 0.12.0
Grammar updates for C3 0.8.4.

- Renamed field `mutability_contract` -> `modifier`
- Added `doc_comment_require_parameter`

## 0.11.0
- Added supertype `expression` (does not change tree structure but is matchable)
- Added `ct_expr`, wrapping `$vaarg`, `$eval`, `$stringify`, `$reflect`, `lengthof`, `$embed`, `$defined`, `$feature`
- Include `fn void() {}` style lambda in `lambda_expr`
- `(bytes_expr (bytes_literal))` collapsed to `(bytes_literal)` (make consistent with string literals)
- Fix poor error recovery due to external scanner not handling error state correctly and consuming all text

## 0.10.0
Grammar updates for C3 0.8.0.

- Extract `ct_error_stmt` from `ct_assert_stmt`
- Removed `flat_path`
- Removed `enum_arg`
- Share `enum_spec` between enum and constdef
- Enum/constdef values now take the form `(enum_constant args: (initializer_list))` for enum args and `(enum_constant '=' right: (_))` for constdef values 

## 0.9.0
Grammar updates for C3 0.7.11.

- Added `defer_catch_ident`, wrapping `(catch ident)`
- Added `import_path` node, combining `path_ident` and `attributes`
- Extract semicolon from `declaration` and `const_declaration` (#50)
- Support `.$abc` eval shorthand
- Support doc comments on declarations
- Support `constdef`

## 0.8.3
Grammar updates for C3 0.7.8.

- Support `int $foo...` arguments
- Support `@param ...`
- Support `@simd`
- Relaxed generic arguments

## 0.8.2
Grammar updates for C3 0.7.7.

- Added `enum Foo : const` 
- Update doc contract grammar
- Update real and integer literals
- Fixed `bfloat16` -> `bfloat`
- Support module alias
- Support attributes on `var` declarations for `@safeinfer`
- Support declarations in `$defined`
- Support `$kindof`
- Support default vararg parameters
- Support compile-time ternary `???`
- Support type as expression
- Support `.[0]` (maybe-deref) expressions
- Support attributes for typedef (`@simd`, `@align`)
- Support `#!` as first line
- Fix not supporting `foo(x: ...y)` in the case of `macro bar(y = ...)`
- Improved error recovery when typing a function that doesn't have a body yet (#41)

## 0.8.1
Grammar updates for C3 0.7.3.

- Update `$assert` and `$error` grammar
- Added `d` type suffix for real literals
- Allow `var $Type = <expr>` (remove type requirement)
- Allow `$Type = <expr>` (remove type requirement)
- Allow `$assignable(<expr>, <expr>)` (remove type requirement)

## 0.8.0
- Split `builtin` into `builtin_const` and `builtin` (callable)
- Added field name `description` to `doc_comment_contract`
- Added `path_type_ident`, encapsulating module path and `path_ident`
- Added `ident_expr`, encapsulating module path and `[(const_ident) (ident) (at_ident)]` or `[(ct_ident) (hash_ident)]`
- Removed `module_type_ident`
- Removed `module_ident_expr`
- Renamed `enum_param_declaration` -> `enum_param`
- Renamed `arg` -> `initializer_element`

## 0.7.0
- Removed `base_type` 
- Removed `local_decl_storage`
- Removed `global_storage`
- Removed `decl_after_type`
- Removed `declaration_stmt (const_declaration)` in favor of `const_declaration`
- `declaration_stmt` changed to contain `declaration` or `const_declaration`
- `global_declaration` changed to contain `declaration`, `const_declaration` or `func_declaration`
- Declarations are now in the form `(declaration name: ([(ident) (ct_ident)]))` or `(declaration (identifier_list))`
- Use `paren_expr` in more places
- `$vaarg[..]`, `$vaexpr[..]`, `$vaconst[..]` is now a `subscript_expr`
- Moved `for (...)` parenthesis from `for_stmt` into `for_cond`
- Added `ct_for_cond`
- Renamed `module` -> `module_declaration`
- Renamed `var_decl` -> `var_declaration`
- Renamed `attr_param` -> `attribute_param`
- Renamed `generic_params` -> `generic_param_list`
- Renamed `generic_arguments` -> `generic_arg_list`
- Renamed `parameter_default` -> `param_default`
- Renamed `parameter` -> `param`
- Renamed `attr_param` -> `attribute_arg`
- Renamed `fn_parameter_list` -> `func_param_list`
- Renamed `macro_parameter_list` -> `macro_param_list`
- Renamed `enum_parameter_list` -> `enum_param_list`
- Added `attribute_arg_list`
- Added `call_arg_list`
- Removed `call_invocation` in favor of `call_arg_list`
- Removed `path_type_ident` in favor of `type_ident` and `module_type_ident`
- Removed `interface` node
- Renamed `interface_impl` -> `interface_impl_list`
- Removed `path_const_ident`
- Relaxed `@return?` parsing
- Added indents.scm

## 0.6.0
- Added parsing of doc comment contracts (#33)
- Added ll/ull integer suffix
- Removed `alias_path_ident` and `alias_path_at_ident`
- Removed `typeid` token for `access_ident` (now resolved as `ident`)
- Rule `param_path_element` now expects an `access_ident` after `.` instead of a base expression 
- Relaxed and refactored alias declaration
- Improved parsing of byte literals
- Allow parenthesis for types where expressions are expected
- Allow parenthesis for field/type access expressions
- `Type.CONST` now parses as `(type_access_expr type: (...) field: (access_ident (const_ident)))` (`const_ident` is wrapped by `access_ident` for the field)
- Fixed generic type method alias (`alias foo = Type{int}.method`)
- Fixed not parsing named type `$Foo:` and hash `#foo:` arguments
- Fixed `$defined(Type)` error
- Fixed not parsing interface parents
- Fixed `alias foo = Type[].method`
- Fixed function signature not allowing attributes
- Fixed negative asm integer/real literals
- Fixed 0.5.3 regression: Resolve parameter `$Type` as `(type (base_type (ct_type_ident)))` again (`$Type ident` is a valid parameter for lambda functions in macros)
- Fixed not parsing attributes for bitstruct members
- Fixed `$vasplat` in initializer lists
- Fixed tree-sitter reporting an error when a block comment ends with EOF due to missing an expected token

## 0.5.3
- Fixed parsing of `macro foo($Type = Type)` (default argument of type parameter)
- Resolve parameter `$Type` of `macro foo($Type)` as `(ct_type_ident)` instead of `(type (base_type (ct_type_ident)))`

## 0.5.2
- Added rule `ct_else_stmt` encapsulating `$else` blocks
- Updated queries

## 0.5.1

- Parse `@operator` overloads
- Added rule `overload_operator`
- Added field `name` to `alias_declaration`
- Fixed not parsing attributes for `faultdef`

## 0.5.0

Preliminary grammar for C3 0.7.

- Updated syntax for C3 0.7
- Added rule `generic_type_ident`, wrapping `type_ident`/`module_type_ident` and `generic_arguments`
- Added `attrdef_declaration` + `attribute_list`
- `define_path_ident` -> `alias_path_ident`
- `define_path_at_ident` -> `alias_path_at_ident`
- `fault_declaration` -> `faultdef_declaration`
- `define_declaration` -> `alias_declaration`
- `distinct_declaration` -> `typedef_declaration`
- Renamed `func_typedef` -> `func_signature`
- Removed `typedef_type`, now inlined into `alias_declaration`
- Removed `define_ident`, now inlined into `alias_declaration`
- Removed `define_attribute`

## 0.4.1

### Changes
- Fixed `enum Foo : Bar {}` and `bitstruct Foo : Bar {}` (conflict with new generics syntax)
- Added missing `defer (catch ...)` syntax

## 0.4.0

### Changes
- Switch to new generics syntax
- Removed `Type {...}` grammar
- Added rule `typed_initializer_list` for `(Type) {...}` with precedence over cast

## 0.3.2

Final grammar for C3 0.6.7.

### Changes
- Revert tree-sitter ABI version back to 14
- Fixed not permitting empty compile-time switch body

## 0.3.1

### Changes
- Added rule for short function syntax `fn int test() => @pool() { return 1; }`

## 0.3.0

### Changes
- Added grammar for inline enums
- Removed experimental `<[]>` syntax
- Updated highlights.scm

## 0.2.5

### Changes

- Fixed incomplete char literal grammar
- Renamed rule `character` to `char_content` for char literal content that is not an escape sequence

## 0.2.4

### Changes

- Added experimental `[?]` and `<[ ]>` syntax for C3 0.6.7
- Added splat for initializers

## 0.2.3

### Changes

- Added rule for doc comment contracts
- Added highlighting for @require / @ensure / @deprecated contracts

## 0.2.2

### Changes

- Update C3 grammar to 0.6.3
- Added rule `call_arg`, replacing `arg` for call arguments
- Added field `name` to `call_arg`

## 0.2.1

### Changes

- Update C3 grammar to 0.6.2

## 0.2.0

### Changes

- Extracted new rule `bitstruct_member_declaration`
- Extracted new rule `access_eval`
- Added field `name` to `distinct_declaration`
- Added field `name` to `const_declaration`
- Added field `type` to `bitstruct_member_declaration`
- Added field `body` to `bitstruct_body`
- Added field `return_type` to `lambda_declaration`
- Added fields `type` and `name` to `parameter`
- Added field `name` to `var_decl`
- Added field `return_type` to `func_typedef`
- Added field `name` to `enum_param_declaration`
- Removed rule `multi_declaration`
- Removed rule `optional_type`, it's now `type` with an optional '!' token at the end
- Renamed rule `suffix_expr` to `optional_expr`
- Rule `multi_declaration` inlined into `global_declaration`
- Relaxed bitstruct members
- Relaxed enum body to be empty
- Relaxed fault body to be empty
- Relaxed optional types
- `macro_declaration` now always has a `macro_header`, previously it could have a `func_header`
- Fixed not accepting optional types where it's permitted
- Fixed/improved parameter grammar
- Fixed incorrect ternary precedence
- Fixed not permitting assignment expressions in some cases
- Fixed try-unwrap chain
