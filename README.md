# Amigoscode Java Exercises

Guided hands-on exercises for the Java learning path on
[Amigoscode Academy](https://skool.com/amigoscode-academy).

## Tech Stack

- Java 25
- Maven
- JUnit 5, AssertJ & Mockito (for testing exercises)

## Branches

| Branch | Description |
|--------|-------------|
| `main` | Solutions so far (chapters 1 and 2); later chapters still have TODOs |
| `exercises` | All exercises unsolved, in the original folder layout without number prefixes |

## How to Use

1. Checkout the exercises branch:
   ```bash
   git checkout exercises
   ```
2. Open the project in IntelliJ IDEA
3. Follow the exercises below in order - each course is a package
4. Use the **TODO tool window** (`View > Tool Windows > TODO`) to jump to exercise locations in the code
5. Stuck? Check the solutions for chapters 1 and 2 on `main`:
   ```bash
   git checkout main
   ```

File paths in the tables below are those on `main`, relative to `com/amigoscode/`.

## Prerequisites

**Java 25 is required.** This project will not compile with older Java versions. Make sure you have Java 25 installed before starting.

You can check your Java version with:
```bash
java -version
```

## Course Order

The exercises follow the Java roadmap in this recommended order:

| # | Package | Course(s) | Exercises |
|---|---------|-----------|-----------|
| 1 | `_1_beginners` | Java For Beginners | 69 |
| 2 | `_2_developers` | Java For Developers | 130 |
| 3 | `_3_oop` | Object Oriented Programming | 95 |
| 4 | `_4_datastructures` | Data Structures | 99 |
| 5 | `_5_generics` | Generics | 70 |
| 6 | `_6_functionalinterfaces` | Functional Interfaces | 76 |
| 7 | `_7_streams` | Streams Essentials + Java Streams | 152 |
| 8 | `_8_testing` | Unit Testing Essentials + Unit Testing + Mockito | 126 |
| **Total** | | **11 courses** | **817** |

## Exercise Breakdown

<details>
<summary><strong>Java For Beginners (69 exercises)</strong></summary>

| # | File | TODOs | Topic |
|---|------|-------|-------|
| 01 | `_1_beginners/_01_Variables.java` | 7 | Variable declaration and data types |
| 02 | `_1_beginners/_02_Operators.java` | 7 | Arithmetic, comparison, logical, and ternary operators |
| 03 | `_1_beginners/_03_TypeCasting.java` | 6 | Implicit/explicit casting and type conversion |
| 04 | `_1_beginners/_04_ConditionalStatements.java` | 7 | if/else, switch statements, switch expressions |
| 05 | `_1_beginners/_05_LoopExercises.java` | 8 | for, while, do-while, enhanced for, nested loops |
| 06 | `_1_beginners/_06_ArrayExercises.java` | 7 | Array declaration, access, iteration, and summing |
| 07 | `_1_beginners/_07_MethodExercises.java` | 7 | Method creation, return types, overloading |
| 08 | `_1_beginners/_08_StringExercises.java` | 8 | String methods (length, substring, split, equals) |
| 09 | `_1_beginners/_09_ScannerExercises.java` | 6 | Reading user input with Scanner |
| 10 | `_1_beginners/_10_MiniProject.java` | 6 | Simple calculator combining all concepts |

</details>

<details>
<summary><strong>Java For Developers (130 exercises)</strong></summary>

| # | File | TODOs | Topic |
|---|------|-------|-------|
| 01 | `_2_developers/_01_loops/LoopExercises.java` | 7 | Nested loops, break/continue, patterns |
| 02 | `_2_developers/_02_conditionals/IfStatements.java` | 6 | Ternary, complex conditions, switch expressions |
| 03 | `_2_developers/_03_packages/PackageDemo.java` | 5 | Imports, static imports, fully qualified names |
| 04 | `_2_developers/_04_accessmodifiers/AccessModifiers.java` | 6 | public, private, protected, default |
| 05 | `_2_developers/_04_accessmodifiers/AccessDemo.java` | 5 | Accessing modifiers from another class |
| 06 | `_2_developers/_05_methods/MethodOverloading.java` | 7 | Method overloading with different parameters |
| 07 | `_2_developers/_05_methods/VarArgs.java` | 6 | Variable-length arguments |
| 08 | `_2_developers/_06_strings/StringMethods.java` | 8 | equals, compareTo, contains, replace, split |
| 09 | `_2_developers/_06_strings/StringBuilderExercises.java` | 6 | StringBuilder operations |
| 10 | `_2_developers/_07_dates/DateExercises.java` | 7 | LocalDate, LocalDateTime, formatting, parsing |
| 11 | `_2_developers/_08_bigdecimal/BigDecimalExercises.java` | 6 | BigDecimal arithmetic and comparisons |
| 12 | `_2_developers/_09_userinput/UserInputExercises.java` | 6 | Scanner with validation |
| 13 | `_2_developers/_10_exceptions/TryCatch.java` | 7 | try-catch-finally, multi-catch, try-with-resources |
| 14 | `_2_developers/_10_exceptions/CustomException.java` | 6 | Custom checked and unchecked exceptions |
| 15 | `_2_developers/_11_files/FileReading.java` | 6 | Reading files with Files and BufferedReader |
| 16 | `_2_developers/_11_files/FileWriting.java` | 6 | Writing files with Files and BufferedWriter |
| 17 | `_2_developers/_12_classes/ClassesAndObjects.java` | 7 | Classes, constructors, toString, equals |
| 18 | `_2_developers/_12_classes/EnumExercises.java` | 6 | Enums with fields, constructors, methods |
| 19 | `_2_developers/_13_staticmembers/StaticExercises.java` | 6 | Static fields, methods, factory methods |
| 20 | `_2_developers/_14_nullhandling/OptionalExercises.java` | 7 | Optional.of, ofNullable, map, flatMap |

</details>

<details>
<summary><strong>Object Oriented Programming (95 exercises)</strong></summary>

| # | File | TODOs | Topic |
|---|------|-------|-------|
| 01 | `_3_oop/_1_encapsulation/BankAccount.java` | 7 | Private fields, getters/setters, validation |
| 02 | `_3_oop/_1_encapsulation/ImmutablePerson.java` | 6 | Immutable class with final fields |
| 03 | `_3_oop/_2_inheritance/Animal.java` | 5 | Base class with fields and methods |
| 04 | `_3_oop/_2_inheritance/Dog.java` | 6 | Extending, super(), overriding methods |
| 05 | `_3_oop/_2_inheritance/Vehicle.java` | 5 | Base class for vehicle hierarchy |
| 06 | `_3_oop/_2_inheritance/ElectricCar.java` | 6 | Extending, constructor chaining, override |
| 07 | `_3_oop/_3_abstractclasses/Shape.java` | 5 | Abstract class and abstract methods |
| 08 | `_3_oop/_3_abstractclasses/Circle.java` | 5 | Implementing abstract methods |
| 09 | `_3_oop/_3_abstractclasses/Rectangle.java` | 5 | Implementing abstract methods |
| 10 | `_3_oop/_3_abstractclasses/Employee.java` | 7 | Abstract hierarchy with polymorphism |
| 11 | `_3_oop/_4_polymorphism/PaymentProcessor.java` | 7 | Interface, multiple implementations |
| 12 | `_3_oop/_4_polymorphism/ShapeCalculator.java` | 6 | Polymorphic methods, instanceof |
| 13 | `_3_oop/_5_dependencyinjection/NotificationService.java` | 7 | Constructor injection pattern |
| 14 | `_3_oop/_5_dependencyinjection/OrderProcessor.java` | 6 | Depend on abstractions |
| 15 | `_3_oop/_6_solid/SolidExercises.java` | 8 | All 5 SOLID principles |

</details>

<details>
<summary><strong>Data Structures (99 exercises)</strong></summary>

| # | File | TODOs | Topic |
|---|------|-------|-------|
| 01 | `_4_datastructures/_1_arrays/ArrayBasics.java` | 7 | Create, fill, search, sort arrays |
| 02 | `_4_datastructures/_1_arrays/TwoDArrays.java` | 6 | 2D array traversal (matrix) |
| 03 | `_4_datastructures/_2_arraylist/ArrayListBasics.java` | 7 | Add, remove, contains, iterate |
| 04 | `_4_datastructures/_2_arraylist/ArrayListOperations.java` | 7 | Sort, reverse, max, subList, toArray |
| 05 | `_4_datastructures/_3_stacks/StackExercises.java` | 7 | Push, pop, peek, balanced brackets |
| 06 | `_4_datastructures/_4_queues/QueueExercises.java` | 7 | Queue, PriorityQueue operations |
| 07 | `_4_datastructures/_5_linkedlists/LinkedListExercises.java` | 7 | addFirst, addLast, Iterator |
| 08 | `_4_datastructures/_5_linkedlists/LinkedListVsArrayList.java` | 5 | Performance comparison |
| 09 | `_4_datastructures/_6_sets/HashSetExercises.java` | 7 | Add, contains, remove duplicates |
| 10 | `_4_datastructures/_6_sets/TreeSetExercises.java` | 6 | Sorted set, subSet, headSet |
| 11 | `_4_datastructures/_7_maps/HashMapExercises.java` | 8 | put, get, containsKey, iterate |
| 12 | `_4_datastructures/_7_maps/HashMapWordCount.java` | 6 | Word frequency counter |
| 13 | `_4_datastructures/_7_maps/TreeMapExercises.java` | 6 | Sorted map operations |
| 14 | `_4_datastructures/_7_maps/MapAdvanced.java` | 6 | computeIfAbsent, merge, Map.of |
| 15 | `_4_datastructures/_8_challenge/DataStructureChallenge.java` | 7 | Mini project with multiple structures |

</details>

<details>
<summary><strong>Generics (70 exercises)</strong></summary>

| # | File | TODOs | Topic |
|---|------|-------|-------|
| 01 | `_5_generics/_1_classcastexception/ClassCastProblem.java` | 5 | Why generics are needed |
| 02 | `_5_generics/_2_typeparameters/TypeParameterBasics.java` | 6 | Generic class Container&lt;T&gt; |
| 03 | `_5_generics/_3_genericclasses/Box.java` | 6 | Generic Box&lt;T&gt; class |
| 04 | `_5_generics/_3_genericclasses/Pair.java` | 7 | Two type parameters Pair&lt;K,V&gt; |
| 05 | `_5_generics/_4_genericmethods/GenericMethods.java` | 7 | Generic static methods |
| 06 | `_5_generics/_4_genericmethods/GenericSwap.java` | 5 | Generic swap and reverse |
| 07 | `_5_generics/_5_boundedtypes/UpperBound.java` | 7 | &lt;T extends Number&gt; |
| 08 | `_5_generics/_5_boundedtypes/MultipleBounds.java` | 5 | Multiple type bounds |
| 09 | `_5_generics/_6_wildcards/UnboundedWildcard.java` | 5 | List&lt;?&gt; |
| 10 | `_5_generics/_6_wildcards/UpperBoundedWildcard.java` | 6 | &lt;? extends Number&gt; |
| 11 | `_5_generics/_6_wildcards/LowerBoundedWildcard.java` | 6 | &lt;? super Integer&gt; |
| 12 | `_5_generics/_7_typeerasure/TypeErasureDemo.java` | 5 | Type erasure behavior |

</details>

<details>
<summary><strong>Functional Interfaces (76 exercises)</strong></summary>

| # | File | TODOs | Topic |
|---|------|-------|-------|
| 01 | `_6_functionalinterfaces/_1_gettingstarted/FunctionalInterfaceBasics.java` | 6 | @FunctionalInterface and lambdas |
| 02 | `_6_functionalinterfaces/_1_gettingstarted/LambdaExpressions.java` | 7 | Lambda syntax and usage |
| 03 | `_6_functionalinterfaces/_1_gettingstarted/MethodReferences.java` | 6 | Static, instance, constructor refs |
| 04 | `_6_functionalinterfaces/_2_functionalinterfaces/FunctionExercise.java` | 7 | Function, andThen, compose |
| 05 | `_6_functionalinterfaces/_2_functionalinterfaces/BiFunctionExercise.java` | 5 | BiFunction |
| 06 | `_6_functionalinterfaces/_2_functionalinterfaces/ConsumerExercise.java` | 7 | Consumer, BiConsumer |
| 07 | `_6_functionalinterfaces/_2_functionalinterfaces/PredicateExercise.java` | 7 | Predicate, and/or/negate |
| 08 | `_6_functionalinterfaces/_2_functionalinterfaces/SupplierExercise.java` | 6 | Supplier for lazy creation |
| 09 | `_6_functionalinterfaces/_3_extending/ExtendingInterfaces.java` | 6 | Extending functional interfaces |
| 10 | `_6_functionalinterfaces/_3_extending/CombinatorPattern.java` | 7 | Validation combinator pattern |
| 11 | `_6_functionalinterfaces/_4_callbacks/CallbackExercise.java` | 6 | Callback pattern with Consumer |
| 12 | `_6_functionalinterfaces/_4_callbacks/EventProcessor.java` | 6 | Event-driven processing |

</details>

<details>
<summary><strong>Java Streams (152 exercises)</strong></summary>

| # | File | TODOs | Topic |
|---|------|-------|-------|
| 01 | `_7_streams/_1_basics/CreatingStreams.java` | 6 | Stream.of, Arrays.stream, generate |
| 02 | `_7_streams/_1_basics/FilterBasics.java` | 6 | Filtering lists |
| 03 | `_7_streams/_1_basics/MapBasics.java` | 6 | Mapping/transforming elements |
| 04 | `_7_streams/_1_basics/ForEachAndCollect.java` | 6 | forEach, collect to List/Set |
| 05 | `_7_streams/_1_basics/ReduceBasics.java` | 6 | Reduce operations |
| 06 | `_7_streams/_2_intstreams/IntStreamBasics.java` | 6 | IntStream.range, sum, average |
| 07 | `_7_streams/_2_intstreams/IntStreamIterate.java` | 5 | IntStream.iterate, LongStream |
| 08 | `_7_streams/_3_minmax/MinMax.java` | 6 | Finding min/max with Comparator |
| 09 | `_7_streams/_4_duplicates/DistinctExercise.java` | 6 | distinct(), collect to Set |
| 10 | `_7_streams/_5_filtering/FilterExercise.java` | 7 | Complex filter conditions |
| 11 | `_7_streams/_5_filtering/TakeWhileDropWhile.java` | 6 | takeWhile, dropWhile |
| 12 | `_7_streams/_5_filtering/FindAndMatch.java` | 7 | findFirst, anyMatch, allMatch |
| 13 | `_7_streams/_6_transformations/MapExercise.java` | 6 | Map objects to different types |
| 14 | `_7_streams/_6_transformations/FlatMapExercise.java` | 7 | Flatten nested structures |
| 15 | `_7_streams/_6_transformations/ReduceExercise.java` | 6 | Custom reduce operations |
| 16 | `_7_streams/_7_statistics/CountMinMax.java` | 6 | count, min, max on objects |
| 17 | `_7_streams/_7_statistics/AverageAndSum.java` | 6 | mapToInt, average, sum |
| 18 | `_7_streams/_7_statistics/SummaryStatistics.java` | 5 | IntSummaryStatistics |
| 19 | `_7_streams/_7_statistics/GroupingBy.java` | 7 | Collectors.groupingBy |
| 20 | `_7_streams/_7_statistics/GroupingAndCounting.java` | 6 | groupingBy + counting |
| 21 | `_7_streams/_8_sorting/SortingExercise.java` | 7 | sorted() with Comparator |
| 22 | `_7_streams/_9_joiningstrings/JoiningExercise.java` | 5 | Collectors.joining |
| 23 | `_7_streams/_10_collectors/CollectorsExercise.java` | 7 | toMap, partitioningBy, teeing |
| 24 | `_7_streams/_11_understanding/LazyStreams.java` | 5 | Lazy evaluation, short-circuiting |
| 25 | `_7_streams/_12_challenge/StreamsChallenge.java` | 8 | Full pipeline challenge |

</details>

<details>
<summary><strong>Unit Testing + Mockito (126 exercises)</strong></summary>

**Source classes** (in `src/main/java`):

| File | Description |
|------|-------------|
| `_8_testing/_1_firsttest/Calculator.java` | Calculator (add, subtract, multiply, divide) |
| `_8_testing/_2_assertions/StringUtils.java` | String utilities (palindrome, reverse, capitalize) |
| `_8_testing/_3_scenarios/GradeCalculator.java` | Grade calculator (score to letter grade) |
| `_8_testing/_5_assertj/Person.java` | Person class for AssertJ exercises |
| `_8_testing/_6_parameterized/EmailValidator.java` | Email validation |
| `_8_testing/_7_exceptions/BankAccount.java` | Bank account with exception handling |
| `_8_testing/_8_tdd/PasswordValidator.java` | Empty - implement via TDD |
| `_8_testing/_8_tdd/ShippingCostCalculator.java` | Empty - implement via TDD |
| `_8_testing/_9_mocking/*.java` | Interfaces and classes for mocking exercises |

**Test classes** (in `src/test/java`):

| # | File | TODOs | Topic |
|---|------|-------|-------|
| 01 | `_8_testing/_1_firsttest/CalculatorTest.java` | 7 | First unit test, assertEquals |
| 02 | `_8_testing/_2_assertions/StringUtilsTest.java` | 7 | assertTrue, assertFalse, assertAll |
| 03 | `_8_testing/_2_assertions/AssertThrowsTest.java` | 6 | assertThrows, exception messages |
| 04 | `_8_testing/_3_scenarios/GradeCalculatorTest.java` | 8 | Test scenarios and boundaries |
| 05 | `_8_testing/_4_junitfeatures/JunitFeaturesTest.java` | 8 | BeforeEach, Nested, Repeated, Tags |
| 06 | `_8_testing/_5_assertj/PersonTest.java` | 8 | AssertJ fluent assertions |
| 07 | `_8_testing/_6_parameterized/EmailValidatorTest.java` | 6 | @ParameterizedTest, @ValueSource |
| 08 | `_8_testing/_6_parameterized/CsvSourceTest.java` | 5 | @CsvSource, @CsvFileSource |
| 09 | `_8_testing/_7_exceptions/BankAccountTest.java` | 7 | assertThatThrownBy |
| 10 | `_8_testing/_8_tdd/PasswordValidatorTest.java` | 8 | TDD - write tests first |
| 11 | `_8_testing/_8_tdd/ShippingCostCalculatorTest.java` | 6 | TDD exercise |
| 12 | `_8_testing/_9_mocking/FirstMockTest.java` | 6 | @Mock, when/thenReturn, verify |
| 13 | `_8_testing/_9_mocking/MatchersTest.java` | 6 | any(), argThat(), eq() |
| 14 | `_8_testing/_9_mocking/VerifyInteractionsTest.java` | 7 | verifyNoInteractions, times, never |
| 15 | `_8_testing/_9_mocking/ArgumentCaptorTest.java` | 6 | ArgumentCaptor, @Captor |
| 16 | `_8_testing/_9_mocking/BDDMockitoTest.java` | 6 | given/willReturn, then/should |
| 17 | `_8_testing/_9_mocking/AdvancedMockingTest.java` | 7 | Answer, InOrder, spy, timeout |
| 18 | `_8_testing/_9_mocking/ClockMockingTest.java` | 6 | Mock Clock for time-dependent logic |
| 19 | `_8_testing/_9_mocking/ProductServiceTest.java` | 7 | Full mocking exercise |

</details>

## Community

Join the [Amigoscode Academy](https://skool.com/amigoscode) to get help,
share your progress, and connect with other learners.
