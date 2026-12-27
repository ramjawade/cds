# Example: a reading goal

One feature, from idea to approved design. The app is **Shelf**, a made-up app that keeps track of the
books you read.

> This is a practice run. Claude played every person in it: Ravi the designer, Priya the project
> manager and Lee the UI designer. The designs, decisions and reasons below are the ones from that run.
> It used version 0.4.0 plus an early draft of the two approvals. Impeccable's own commands were mostly
> done by hand, and the canvas was a local copy, not an online one.

## 1. Idea

A reader sets how many books to finish this year, and sees how far they have got.

- **In:** set the goal, change it, see the progress.
- **Out:** reminders, sharing, statistics.

## 2. Prototype: three versions

![The picker, with the versions Ring, Shelf and On the list](../images/picker.gif)

| Version | Idea | Result |
|---|---|---|
| **Ring** | A progress ring on its own screen | Chosen |
| **Shelf** | One slot for each book in the goal | A large goal makes a very long wall of slots |
| **On the list** | A card above the list of books | It sits inside another feature's screen |

*Recorded again later in the current picker, with a goal of 24 already set.*

## 3 and 4. Critique, then product approval: no

Claude noted five small problems and asked for approval. Priya said **no**:

> A yearly goal is worth building, and the Ring view is clear. But "progress so far" is half the point,
> and nothing in the product can produce it: no finished date is recorded.

The "9 books" on the screen was made up. The app had no way to count finished books, and this came up
before anyone wrote code.

## Back to the idea

The description changed. A reader can now mark a book as finished, with a date, and only dates in this
year count. Claude made three new versions around the ring. Priya said **yes**, with two fixes:

- say which books are finished but have no date, because they are not counted;
- show only one main button when there is no goal.

## 5 and 6. Detail and design review

Claude built all 16 states:

![All sixteen states on a phone](../images/states.png)

The review checked every state at five widths, in light and dark. It found that the ring was cut off when
text is set to 200%, and that was fixed.

## 7 and 8. Canvas and design approval: yes

Lee compared the canvas with the design system and said **yes**. The progress ring and the date field were
new, so they were accepted and added to the design system.

One problem stayed open and was passed on to the build: on a very small phone (320 px) with text at 200%,
the date and book fields cut off their text.

## The approved design

![The final design on a laptop, and on a phone in light and dark](../images/final-design.png)
