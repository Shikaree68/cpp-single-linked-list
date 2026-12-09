<p align="center"><sub><b>Русский</b> · <a href="#english">English</a></sub></p>

# cpp-single-linked-list

[![CI](https://github.com/Shikaree68/cpp-single-linked-list/actions/workflows/ci.yml/badge.svg)](https://github.com/Shikaree68/cpp-single-linked-list/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Учебная реализация односвязного списка `SingleLinkedList<T>` с фиктивным
головным узлом, итераторами и полным набором операций вставки и удаления.

## Возможности

- `PushFront`, `PopFront`, `InsertAfter`, `EraseAfter`, `Clear`.
- Итераторы `begin`/`end`, `before_begin`, константные итераторы.
- `GetSize`, `IsEmpty`, `initializer_list`, копирование и копирующее присваивание.
- Операторы сравнения `==`, `!=`, `<`, `<=`, `>`, `>=`.
- Тесты с `DeletionSpy`, проверяющие удаление элементов и отсутствие утечек.

## Сборка и тесты

```bash
cd single-linked-list
g++ -std=c++17 -Wall -Wextra -pedantic main.cpp -o single_linked_list_tests
./single_linked_list_tests
```

Проверки построены на `assert`; успешный запуск завершается с кодом 0.

## Структура

- `single-linked-list/single-linked-list.h` — реализация списка.
- `single-linked-list/main.cpp` — тесты.

## English

A study singly linked list with a sentinel head node, iterators,
`PushFront`/`PopFront`, `InsertAfter`/`EraseAfter`, `Clear`, size queries,
initializer lists, comparisons and move support. Build the assert-based tests
with `cd single-linked-list && g++ -std=c++17 main.cpp -o single_linked_list_tests`.

## Лицензия

MIT — см. [LICENSE](LICENSE).
