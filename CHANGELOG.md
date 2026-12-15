## 2.1.0
 - Replaced `test` with `test_api` as runtime dependency. This fixes version solving conflicts with packages that need a newer `analyzer`, like `injectable_generator` (#32).
 - Minimum supported version is now Flutter 3.47 / Dart 3.13.
 - Pure Dart users need to add `test` to their own `dev_dependencies`.

## 2.0.3
 - Added guard clause in `extractFunctionArgumentsSignature` to prevent `RangeError` on unexpected error formats.
 - Exported `CustomDescriptionBuilder`.
 - Fixed typo `customDiscriptionBuilder` in documentation.
 - Fixed truncated doc comment on `ListTestParametersEx`.
 - Removed duplicate test.
 - Fixed minor typos in documentation and tests.
 - added a skill for writing parameterized tests

## 2.0.2
 - Update dependencies
   - Update `very_good_analysis` to `10.0.0`
   - Update `test` to `1.26.2`
   - Update `meta` to `1.16.0`
   - Updated `stack_trace` to `1.12.1`
   - Added topics: [test, testing, parameterized] to pubspec.yaml
   - Added small explanation to README.md about Future.error usage in tests.
   - Updated dart formatting.

## 2.0.1
 - Updated dependencies
   - sdk to `>=3.4.0 <4.0.0`
   - `test` to `1.25.7`
   - `meta` to `1.15.0`
   - `very_good_analysis` to `6.0.0`

## 2.0.0
- Rework internal implementation of the packages. Resulting in no need for specifying the number of parameters in the function name.
```dart
parameterizedTest('No more numbered function!', [
    [1, 'two', 3],
    [4, 'five',6],
  ], 
  (int value, String text, int secondValue) {
    print('$value $text $secondValue');
}); 
```
- **BREAKING**: Numbered functions are removed (p1,p2, parameterizedTest2, parameterizedTest3 etc.). Use the base functions instead.
- Added extra examples in the README.md

## 1.1.3
 - Added `CustomDescriptionBuilder` to build custom test description for all executed tests.
   For example:
   ```dart
   parameterizedTest2(
     'Test with custom description',
     [
      [1, 2],
      [3, 4],
     ],
     (int a, int b) => expect(a+b, isPositive),
      customDescriptionBuilder: (groupDescription, index, values) => '🚀[$index] $groupDescription: <<${values.join('|')}>>',
   );
   ```
   
  Prints:
```
Test with custom description 🚀[1] Test with custom description: <<1|2>>
Test with custom description 🚀[2] Test with custom description: <<3|4>>
```

## 1.1.2
 - Added #13: String values are wrapped with quotes in test output. This makes it easier to see if a string value is empty or contains spaces.
 - Updated lints package
 - Fixed small lint issue

## 1.1.1
- Exported parameterizedGroup base and numeric and parameterizedTest from parameterized_test numeric functions.

## 1.1.0
 - Added separate numbered functions for `parameterizedTest` and `parameterizedGroup` specifying the number of arguments.
 - Fixes bug where async test weren't properly passed to the test framework.
 - Update to dart 3.

## 1.0.0

Major rework on `parameterized_test` which includes:

- DISCONTINUED `parameterized_source` package
    - DEPRECATED `ParameterizedSource.csv`
    - DEPRECATED `ParameterizedSource.value`
    - DEPRECATED `ParameterizedSource.values`
- DISCONTINUED `flutter_parameterized_test` package
- Added new TestParameters class for providing the test body to execute.The package has
  implementation for TestParameters support up to 10 arguments.
- Added extensions `withTestOptions` for providing test options to test values.
- Added `parameterizedGroup`.

## 1.0.0-rc2

- Added `parameterizedGroup`.

## 1.0.0-rc1

- DISCONTINUED `parameterized_source` package
    - DEPRECATED `ParameterizedSource.csv`
    - DEPRECATED `ParameterizedSource.value`
    - DEPRECATED `ParameterizedSource.values`
- DISCONTINUED `flutter_parameterized_test` package
- Added new TestParameters class for providing the test body to execute.The package has
  implementation for TestParameters support up to 10 arguments.
- Added extensions `withTestOptions` for providing test options to test values.

## 0.2.1

- Fixed issues with wrong dependencies

## 0.2.0

- Fixed some issues with seperate parameterized_test variances

## 0.1.0

- Created flutter variance of parameterized_test

## 0.0.5

- Updated some dependencies

## 0.0.4

- Fixed some formatting

## 0.0.3

- Fixed README markdown formatting for pub.dev

## 0.0.2

- Fixed dependency warnings for publishing

## 0.0.1

- Initial version.
