**IMPORTANT**: The PHPCompatibility 9.0 release contains **breaking changes**. Please read the below information carefully before upgrading!

## Table of contents

- [Highlighted Changes](#highlighted-changes)
- [Upgrade instructions](#upgrade-instructions)
    * [Overview of all the sniff renames:](#overview-of-all-the-sniff-renames)

## Highlighted Changes

All sniffs have been placed in meaningful categories and a number of sniffs have been renamed to have more consistent, meaningful and future-proof names.

Both the `PHPCompatibilityJoomla` [[GH][gh-phpcompat-joomla] | [Packagist][packagist-phpcompat-joomla]] as well as the `PHPCompatibilityWP` [[GH][gh-phpcompat-wp] | [Packagist][packagist-phpcompat-wp]] rulesets have already been adjusted for this change and have released a new version which is compatible with this version of PHPCompatibility.

Aside from those CMS-based rulesets, this project now also offers a number of polyfill-library specific rulesets, such as `PHPCompatibilityPasswordCompat` [[GH][gh-phpcompat-passwordcompat] | [Packagist][packagist-phpcompat-passwordcompat]] for @ircmaxell's [`password_compat`][polyfills-password_compat] libary, `PHPCompatibilityParagonieRandomCompat` and `PHPCompatibilityParagonieSodiumCompat` [[GH][gh-phpcompat-paragonie] | [Packagist][packagist-phpcompat-paragonie]] for the [Paragonie polyfills][polyfills-paragonie] and a number of rulesets related to various [polyfills offered by the Symfony project][polyfills-symfony] [[GH][gh-phpcompat-symfony] | [Packagist][packagist-phpcompat-symfony]].

If your project uses one of these polyfills, please consider using these special polyfill rulesets to prevent false positives.

[polyfills-password_compat]:          https://github.com/ircmaxell/password_compat
[polyfills-paragonie]:                https://github.com/paragonie?utf8=?&q=polyfill
[polyfills-symfony]:                  https://github.com/symfony?utf8=?&q=polyfill
[gh-phpcompat-all]:                   https://github.com/PHPCompatibility/PHPCompatibilityAll
[gh-phpcompat-joomla]:                https://github.com/PHPCompatibility/PHPCompatibilityJoomla
[gh-phpcompat-paragonie]:             https://github.com/PHPCompatibility/PHPCompatibilityParagonie
[gh-phpcompat-passwordcompat]:        https://github.com/PHPCompatibility/PHPCompatibilityPasswordCompat
[gh-phpcompat-symfony]:               https://github.com/PHPCompatibility/PHPCompatibilitySymfony
[gh-phpcompat-wp]:                    https://github.com/PHPCompatibility/PHPCompatibilityWP
[packagist-phpcompat-all]:            https://packagist.org/packages/phpcompatibility/phpcompatibility-all
[packagist-phpcompat-joomla]:         https://packagist.org/packages/phpcompatibility/phpcompatibility-joomla
[packagist-phpcompat-paragonie]:      https://packagist.org/packages/phpcompatibility/phpcompatibility-paragonie
[packagist-phpcompat-passwordcompat]: https://packagist.org/packages/phpcompatibility/phpcompatibility-passwordcompat
[packagist-phpcompat-symfony]:        https://packagist.org/packages/phpcompatibility/phpcompatibility-symfony
[packagist-phpcompat-wp]:             https://packagist.org/packages/phpcompatibility/phpcompatibility-wp


## Upgrade instructions

* If you have `<exclude name="..."/>` directives in your own project's custom ruleset which relate to sniffs from the PHPCompatibility library, you will need to update your ruleset to use the new sniff names.
* If you use the new [PHPCS 3.2+ inline annotations][phpcs-3.2.0-release], i.e. `// phpcs:ignore Standard.Category.SniffName`, in combination with PHPCompatibility sniff names, you will need to update these annotations.
* If you use neither of the above, you should be fine and upgrading should be painless.

[phpcs-3.2.0-release]:       https://github.com/PHPCSStandards/PHP_CodeSniffer/releases/3.2.0

### Overview of all the sniff renames:

| Old Category.SniffName                              | New Category.SniffName                                            |
|-----------------------------------------------------|-------------------------------------------------------------------|
| **PHP**.ArgumentFunctionsUsage                      | **FunctionUse**.ArgumentFunctionsUsage                            |
| **PHP**.CaseSensitiveKeywords                       | **Keywords**.CaseSensitiveKeywords                                |
| **PHP**.ConstantArraysUsingConst                    | **InitialValue**.**New**ConstantArraysUsingConst                  |
| **PHP**.ConstantArraysUsingDefine                   | **InitialValue**.**New**ConstantArraysUsingDefine                 |
| **PHP**.**Deprecated**Functions                     | **FunctionUse**.**Removed**Functions                              |
| **PHP**.**Deprecated**IniDirectives                 | **IniDirectives**.**Removed**IniDirectives                        |
| **PHP**.**Deprecated**MagicAutoload                 | **FunctionNameRestrictions**.**Removed**MagicAutoload             |
| **PHP**.**Deprecated**NewReference                  | **Syntax**.**Removed**NewReference                                |
| **PHP**.**Deprecated**PHP4StyleConstructors         | **FunctionNameRestrictions**.**Removed**PHP4StyleConstructors     |
| **PHP**.**Deprecated**TypeCasts                     | **TypeCasts**.**Removed**TypeCasts                                |
| **PHP**.DiscouragedSwitchContinue                   | **ControlStructures**.DiscouragedSwitchContinue                   |
| **PHP**.DynamicAccessToStatic                       | **Syntax**.**New**DynamicAccessToStatic                           |
| **PHP**.EmptyNonVariable                            | **LanguageConstructs**.**New**EmptyNonVariable                    |
| **PHP**.ForbiddenBreakContinueOutsideLoop           | **ControlStructures**.ForbiddenBreakContinueOutsideLoop           |
| **PHP**.ForbiddenBreakContinueVariableArguments     | **ControlStructures**.ForbiddenBreakContinueVariableArguments     |
| **PHP**.ForbiddenCallTimePassByReference            | **Syntax**.ForbiddenCallTimePassByReference                       |
| **PHP**.Forbidden**ClosureUseVariableNames**        | **FunctionDeclarations**.Forbidden**VariableNamesInClosureUse**   |
| **PHP**.ForbiddenEmptyListAssignment                | **Lists**.ForbiddenEmptyListAssignment                            |
| **PHP**.Forbidden**Function**ParametersWithSameName | **FunctionDeclarations**.ForbiddenParametersWithSameName          |
| **PHP**.ForbiddenGlobalVariableVariable             | **Variables**.ForbiddenGlobalVariableVariable                     |
| **PHP**.ForbiddenNames                              | **Keywords**.ForbiddenNames                                       |
| **PHP**.ForbiddenNamesAsDeclared                    | **Keywords**.ForbiddenNamesAsDeclared                             |
| **PHP**.ForbiddenNamesAsInvokedFunctions            | **Keywords**.ForbiddenNamesAsInvokedFunctions                     |
| **PHP**.ForbiddenNegativeBitshift                   | **Operators**.ForbiddenNegativeBitshift                           |
| **PHP**.ForbiddenSwitchWithMultipleDefaultBlocks    | **ControlStructures**.ForbiddenSwitchWithMultipleDefaultBlocks    |
| **PHP**.InternalInterfaces                          | **Interfaces**.InternalInterfaces                                 |
| **PHP**.LateStaticBinding                           | **Classes**.**New**LateStaticBinding                              |
| **PHP**.**MbstringReplaceE**Modifier                | **ParameterValues**.**RemovedMbstring**Modifier**s**              |
| **PHP**.NewAnonymousClasses                         | **Classes**.NewAnonymousClasses                                   |
| **PHP**.NewArrayStringDereferencing                 | **Syntax**.NewArrayStringDereferencing                            |
| **PHP**.NewClasses                                  | **Classes**.NewClasses                                            |
| **PHP**.NewClassMemberAccess                        | **Syntax**.NewClassMemberAccess                                   |
| **PHP**.NewClosure                                  | **FunctionDeclarations**.NewClosure                               |
| **PHP**.NewConstants                                | **Constants**.NewConstants                                        |
| **PHP**.NewConstantScalarExpressions                | **InitialValue**.NewConstantScalarExpressions                     |
| **PHP**.NewConstVisibility                          | **Classes**.NewConstVisibility                                    |
| **PHP**.NewExecutionDirectives                      | **ControlStructures**.NewExecutionDirectives                      |
| **PHP**.NewFunctionArrayDereferencing               | **Syntax**.NewFunctionArrayDereferencing                          |
| **PHP**.NewFunctionParameters                       | **FunctionUse**.NewFunctionParameters                             |
| **PHP**.NewFunctions                                | **FunctionUse**.NewFunctions                                      |
| **PHP**.NewGeneratorReturn                          | **Generators**.NewGeneratorReturn                                 |
| **PHP**.NewGroupUseDeclarations                     | **UseDeclarations**.NewGroupUseDeclarations                       |
| **PHP**.NewHashAlgorithms                           | **ParameterValues**.NewHashAlgorithms                             |
| **PHP**.NewHeredoc**Initialize**                    | **InitialValue**.NewHeredoc                                       |
| **PHP**.NewIniDirectives                            | **IniDirectives**.NewIniDirectives                                |
| **PHP**.NewInterfaces                               | **Interfaces**.NewInterfaces                                      |
| **PHP**.NewKeywords                                 | **Keywords**.NewKeywords                                          |
| **PHP**.NewLanguageConstructs                       | **LanguageConstructs**.NewLanguageConstructs                      |
| **PHP**.NewMagicClassConstant                       | **Constants**.NewMagicClassConstant                               |
| **PHP**.NewMagicMethods                             | **FunctionNameRestrictions**.NewMagicMethods                      |
| **PHP**.NewMultiCatch                               | **ControlStructures**.NewMultiCatch                               |
| **PHP**.NewNullableTypes                            | **FunctionDeclarations**.NewNullableTypes                         |
| **PHP**.NewReturnTypeDeclarations                   | **FunctionDeclarations**.NewReturnTypeDeclarations                |
| **PHP**.New**Scalar**TypeDeclarations               | **FunctionDeclarations**.New**Param**TypeDeclarations             |
| **PHP**.NewTrailingComma                            | **Syntax**.New**FunctionCall**TrailingComma                       |
| **PHP**.NewTypeCasts                                | **TypeCasts**.NewTypeCasts                                        |
| **PHP**.NewUseConstFunction                         | **UseDeclarations**.NewUseConstFunction                           |
| **PHP**.NonStaticMagicMethods                       | **FunctionDeclarations**.NonStaticMagicMethods                    |
| **PHP**.OptionalRequiredFunctionParameters          | **FunctionUse**.Optional**To**RequiredFunctionParameters          |
| **PHP**.ParameterShadowSuperGlobals                 | **FunctionDeclarations**.**Forbidden**ParameterShadowSuperGlobals |
| **PHP**.**PCRENew**Modifiers                        | **ParameterValues**.**NewPCRE**Modifiers                          |
| **PHP**.**PregReplaceE**Modifier                    | **ParameterValues**.**RemovedPCRE**Modifier**s**                  |
| **PHP**.RemovedAlternativePHPTags                   | **Miscellaneous**.RemovedAlternativePHPTags                       |
| **PHP**.RemovedConstants                            | **Constants**.RemovedConstants                                    |
| **PHP**.RemovedExtensions                           | **Extensions**.RemovedExtensions                                  |
| **PHP**.RemovedFunctionParameters                   | **FunctionUse**.RemovedFunctionParameters                         |
| **PHP**.RemovedGlobalVariables                      | **Variables**.Removed**Predefined**GlobalVariables                |
| **PHP**.RemovedHashAlgorithms                       | **ParameterValues**.RemovedHashAlgorithms                         |
| **PHP**.ReservedFunctionNames                       | **FunctionNameRestrictions**.ReservedFunctionNames                |
| **PHP**.RequiredOptionalFunctionParameters          | **FunctionUse**.Required**To**OptionalFunctionParameters          |
| **PHP**.ShortArray                                  | **Syntax**.**New**ShortArray                                      |
| **PHP**.Ternary**Operators**                        | **Operators**.**NewShort**Ternary                                 |
| **PHP**.ValidIntegers                               | **Miscellaneous**.ValidIntegers                                   |
| **PHP**.**VariableVariables**                       | **Variables**.**NewUniformVariableSyntax**                        |

See the [PHPCompatibility 9.0 release notes](https://github.com/PHPCompatibility/PHPCompatibility/releases/tag/9.0.0) for details about any other changes.