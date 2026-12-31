# Bookim: product concept

[Back to the idea](README.md)

This document unifies two prototypes of the same product, Bookim and BookiYo. Everything here is a plan, and only part of it works in the prototypes. Points marked **(suggestion)** were added while unifying the documents.

## The story behind it

Shachar's child was in second grade and loved reading, and so did the classmates. Their school had no simple and safe way to swap books and to share stories. Bookim was planned for them first.

## What we want to achieve

- Children read more, and choose their books by themselves.
- Families spend less on books.
- Parents and teachers trust the system, and do not have to manage it.
- A group becomes a small community around books.

## Who uses it

| User | What they can do |
|---|---|
| **Parent** | Opens the account and accepts the rules, adds children, joins or opens a group, sees all loans and the reading progress, and reports a problem |
| **Child** | Shares books, looks for books, asks to borrow, approves requests, writes reviews, does missions, and chooses a name to show and an animal character |
| **Group admin** | The parent or teacher who opened the group. Approves new members, sends the invitation link, adds another admin and removes members |
| **Guest** | Sees what Bookim is, before opening an account |

A child has no separate account. The parent signs in and switches to the child's screen.

## The main path: borrowing a book

1. **Find:** the child writes a title, or describes a book in their own words.
2. **Ask:** one big button sends the request to the owner.
3. **Approve:** the owner agrees, and both parents get a message.
4. **Deliver:** the children meet, and both confirm that the book was handed over. Only then does the loan start.
5. **Read:** the return date is shown to both sides.
6. **Return:** both confirm, and the book is available again. **(suggestion)**
7. **Review:** the reader tells the group what they thought.

If no book in the group fits, the helper can suggest another one, to look for in the public library or to buy.

## Sharing a book

The child writes only the title. Bookim finds the author, a short description, a cover and the right age. The child checks the details and approves. The owner can add drawings and stickers to the book's page.

Each book has its own page, with its status (available, on the way, or borrowed until a date), the number of loans and the reviews by other children.

## The helper

The helper is a funny animal character that goes with the child everywhere. In the prototype it is an elephant called Ellie.

- It uses short sentences and kind, encouraging words.
- It suggests books from the child's groups first.
- It learns from "I like it" and "not for me".
- It appears inside the search and the library, and not on a page of its own.

## Motivation

- **Weekly missions:** read a new book, write a review, lend a book.
- **Achievements:** the child always sees the real progress to the next one.
- **History:** all the books I read, when, and what I thought.

Reading and sharing get points, not time in the app. **(suggestion)**

![The achievements page](images/achievements.png)

## Safety

- Only a verified parent can open or join a group.
- Groups are closed, and an admin approves every new member.
- Children appear with the name and the character that they chose, not with a photo.
- The parent enters a year of birth. The system uses it only to calculate the age.
- Bad language is blocked. A child who repeats it is stopped until a person checks.
- Every report is checked by a person, and serious cases go to the authorities.
- Terms of use explain the parent's responsibility and what behaviour is expected.

## Design

- **For the child:** very big buttons, many pictures and little text. No side menu. Soft, rounded shapes and pastel colours.
- **For the parent:** calmer, with a side menu and an overview of children, groups, loans and returns.
- **For both:** one logo, one font, clear contrast, and a layout that works on a phone.
- **Languages:** English, Spanish and Italian first.

![The parent's overview](images/parent-dashboard.png)

## What to build first (suggestion)

1. A parent, a child and one closed group.
2. Sharing a book by its title.
3. The full path of borrowing, with messages to both parents.

Points, the group chat and the smart helper can wait until children really lend books to each other.

## How to know that it works (suggestion)

- How many books each child lends and borrows in a month
- How many books return on time
- How many families are still active after two months

## Later

- Talking to the helper, for younger children
- Stories and games about the books
- More control for parents
- A connection to the school's systems
- Groups for adults: book clubs, workplaces and neighbourhoods

## Open questions

- What happens when a book is lost or damaged?
- Should children be able to chat in the group, or only their parents?
- Who is responsible for a group that a teacher opened?
