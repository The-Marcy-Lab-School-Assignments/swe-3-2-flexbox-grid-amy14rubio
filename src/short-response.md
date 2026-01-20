# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

A **flex container** is the **parent element** that has `display: flex` applied to it, which enables flexbox layout behavior. **Flex items** are the **direct child elements** inside the flex container. To make an element a flex container, you apply `display: flex` to it.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

The **main axis** is the primary direction in which flex items are laid out, and it is determined by the `flex-direction` property. The **cross axis** runs perpendicular to the **main axis**. The `justify-content` property aligns items along the main axis, while `align-items` aligns items along the cross axis.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Flexbox** is best used for layouts where elements are arranged in a **row or column** and their size may depend on its content. **CSS Grid** is better suited for layouts where both **rows and columns** are defined. For example, a **navigation bar** works well with flexbox, while a **product gallery with fixed columns and rows** is better suited for grid.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

The `fr` unit represents a **fraction of the available space** within a grid container. The declaration `grid-template-columns: 1fr 2fr 1fr` creates three columns where the middle column takes up **twice as much space** as the left and right columns. Together, they divide the available space into **four equal parts**.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

A **media query** allows CSS styles to be applied based on **characteristics of the device**. They are important for **responsive web design** because they help layouts **adapt to different screen sizes**. For example:

```css
p {
  font-size: 1rem;
}

@media (min-width: 768px) {
  p {
    font-size: 1.5rem;
  }
}
```

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Mobile-first** design means building styles for **smaller screens first** and then enhancing the layout for larger screens using media queries. This approach improves performance and accessibility on mobile devices. A **desktop-first** design starts with larger screens and then adapts to smaller screens, which can lead to less efficient mobile layouts.
