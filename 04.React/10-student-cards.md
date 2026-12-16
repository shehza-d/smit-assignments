# 10. Student Cards

**Difficulty:** Easy  
**Estimated time:** 20–30 minutes

![assignment preview](./imgs/10-student-cards.jpeg)

## Goal

Build a student directory from an array of objects.

## Starter data

```js
const students = [
  {
    id: 1,
    name: "Ali Khan",
    age: 18,
    course: "Web Development",
    city: "Karachi"
  },
  {
    id: 2,
    name: "Sara Ahmed",
    age: 20,
    course: "Graphic Design",
    city: "Lahore"
  },
  {
    id: 3,
    name: "Ahmed Raza",
    age: 19,
    course: "React JS",
    city: "Islamabad"
  },
  {
    id: 4,
    name: "Ayesha Malik",
    age: 21,
    course: "Web Development",
    city: "Karachi"
  }
];

```

## What to build

1. Create a `StudentCard` component.
2. Use `.map()` to display all students.
3. Pass student details through **props**.
4. Display name, age, course, and city.
5. Use `student.id` as the `key` for each card.
6. Apply basic CSS: padding, border, border-radius, and background color.
7. Use Flexbox or Grid to arrange cards.

## Optional challenges

- Display total students using `students.length`.
- Label students aged 18 or older as “Adult”. Test with a 17-year-old too.
- Add a button to show/hide student details using `useState`.

**Learning outcomes:** JSX, components, props, `.map()`, keys, conditional rendering, and basic CSS.
