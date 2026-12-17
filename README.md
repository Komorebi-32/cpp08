*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 08

## Description

Ninth module of the C++ series at 42. It combines templates with the containers, iterators and algorithms of the standard library.

**What it covers:** templated containers, iterators, `<algorithm>`, extending a container adapter.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `easyPeasyMate` | `easyfind`, which finds an integer in any sequence container and throws if it is missing. |
| `ex01` | `spanThatShit` | `Span`, which stores up to N integers and returns the shortest and longest distance between them. It can be filled from a range of iterators. |
| `ex02` | `zombieComeback` | `MutantStack`, a `std::stack` that can be iterated like the other containers. |

The programs of exercises 01 and 02 are test suites: 38 and 40 checks, all passing.

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp08.git
cd cpp08/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./spanThatShit
...
[TEST] 32,000 numbers: bulk insertion and span calculations
[PASS] large longest = 31999
[PASS] large shortest = 1

================ SUMMARY ================
Passed: 38
Failed: 0
```

## Resources

- [cppreference: containers library](https://en.cppreference.com/w/cpp/container)
- [cppreference: algorithms library](https://en.cppreference.com/w/cpp/algorithm)
- [cppreference: `std::stack`](https://en.cppreference.com/w/cpp/container/stack)
- [Subject of the module](en.subject.cpp08.pdf) (PDF)

### How AI was used

- AI was used as a teaching assistant. Apart from some rare boilerplate, the code of the exercises was not generated with AI.
- It also helped to write the test suites. The prompt is in [`42-cpp-test-assistant.prompt.md`](42-cpp-test-assistant.prompt.md). It asks the assistant to test the code without correcting it.
- Claude (Anthropic) fixed one line of the tests of exercise 02, which did not compile with clang.
- This README was drafted with Claude (Anthropic) from the source code and the subject.
