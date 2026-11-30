# Programming Advices - Course 13: Algorithms & Problem Solving Level 5

This repository contains my custom generic data structure implementations, memory-level pointer architectures, and problem-solving projects completed during **Course 13** of the [Programming Advices](https://programmingadvices.com/) roadmap by Dr. Mohammed Abu-Hadhoud.

---

## Repository Structure & Projects

| # | Folder / Component | Data Structure / Class Built | Core Concepts & Features Implemented |
| :- | :--- | :--- | :--- |
| 01 | `01-Project-1` | `clsDblLinkedList<T>` | Generic Doubly Linked List from scratch (`Node`, `InsertAtBeginning`, `InsertAtEnd`, `InsertAfter`, `DeleteNode`, `Find`, `Reverse`, `Clear`, `GetNode`, `GetItem`, `UpdateItem`). |
| 02 | `02-Project-2` | `clsMyQueue<T>` | Generic Queue (FIFO) built via composition on top of `clsDblLinkedList<T>` (`push`, `pop`, `front`, `back`, `Size`, `IsEmpty`, `Reverse`, `UpdateItem`, `InsertAfter`). |
| 03 | `03-Project-3` | `clsMyStack<T>` | Generic Stack (LIFO) inheriting from `clsMyQueue<T>` by overriding insertion to push at the front (`push`, `pop`, `top`, `bottom`). |
| 04 | `04-Project-4` | `clsDynamicArray<T>` | Custom Dynamic Array managing raw heap memory (`new[]` / `delete[]`), manual resizing (`ReSize`), and index-based insertion/deletion (`InsertAt`, `DeleteItemAt`, `Find`). |
| 05 | `05-Project-5` | `clsMyQueueArr<T>` | Array-backed Generic Queue built using `clsDynamicArray<T>` as the underlying storage engine. |
| 06 | `06-Project-6` | `clsMyStackArr<T>` | Array-backed Generic Stack inheriting from `clsMyQueueArr<T>` for contiguous memory stack operations. |
| 07 | `07-Project-7` | `clsMyString` | Undo / Redo text state engine powered by two `clsMyStackArr<string>` stacks (`_Undo` and `_Redo`) tracking value mutations. |
| 08 | `08-Project-8` | `clsQueueLine` | Ticket Queue & Service Management System generating prefixed tickets, tracking served/waiting clients, and estimating service time using `clsDate.h`. |

---

## Custom Header Libraries

- **Pointer-Based Structures:** `clsDblLinkedList.h`, `clsMyQueue.h`, `clsMyStack.h`
- **Dynamic Array-Based Structures:** `clsDynamicArray.h`, `clsMyQueueArr.h`, `clsMyStackArr.h`
- **Applied System Classes:** `clsMyString.h`, `clsQueueLine.h`
- **Supporting Utilities:** `clsDate.h`, `clsString.h`

---

## Technologies & Environment

- **Language:** C++ (`template <typename T>`, Manual Heap Memory Management, Inheritance & Composition)
- **IDE:** Microsoft Visual Studio
- **Version Control:** Git & GitHub

---
