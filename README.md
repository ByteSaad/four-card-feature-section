# 📊 Frontend Mentor – Four Card Feature Section Solution

This is a solution to the **Four Card Feature Section** challenge on Frontend Mentor.  
Frontend Mentor challenges help you improve your coding skills by building realistic, production-ready UI components.

---

## 📋 Overview

### 🔹 The Challenge

Users should be able to:

- View the feature section in an optimal layout on all screen sizes  
- Experience a clean, centered layout using **CSS Grid**  
- Read content with a clear visual hierarchy and consistent typography  
- See responsive cards that adapt smoothly from mobile to desktop  
- Navigate a semantic and accessible HTML structure  

---

## 🖼️ Screenshot

**Desktop View**  
![Desktop Screenshot](design/desktop-preview.png)

**Mobile View**  
![Mobile Screenshot](design/mobile-preview.png)

---

## 🔗 Links

- **Live Site URL:** [View Live](https://four-card-feature-section-fm-beta.vercel.app/)  

---

## 💡 My Process

### 🔧 Built With

- Semantic **HTML5 markup** (`header`, `main`, `article`)  
- **CSS Custom Properties** for colors & font weights  
- Mobile-first workflow  
- **CSS Grid** for layout and card positioning  
- **Responsive typography using `clamp()`**  
- Component-based BEM-style class naming  
- Google Fonts: **Poppins**

---

## 🧠 What I Learned

### ✔ Responsive Typography with `clamp()`

Using `clamp()` allowed me to create fluid typography that scales smoothly with screen size while staying within defined limits:

`` css
font-size: clamp(1.5rem, 1rem + 1.333vw, 2rem); ``

This ensures the heading text:  
- Never becomes too small on mobile  
- Never grows excessively on large screens  
- Scales naturally between breakpoints  

#### ✔ Structuring Cards with Semantic HTML

Each feature card is wrapped in an `<article>` element, making the layout more meaningful and accessible.  
This approach improves both screen reader navigation and long-term maintainability.

#### ✔ CSS Grid for Complex Layouts

CSS Grid made it possible to:  
- Stack cards vertically on mobile  
- Transition to multi-column layouts on larger screens  
- Precisely position and align cards at desktop widths without extra markup

---

## 📚 Useful Resources

- **MDN – CSS Grid Layout**  
  A complete reference for building flexible, responsive layouts.

- [**Kevin Powell – YouTube Channel**](https://www.youtube.com/@KevinPowell)  
  Excellent explanations of modern CSS, layout strategies, and responsive design patterns.

---

## 👨‍💻 Author

- **Frontend Mentor:** [@Saad Ali](https://www.frontendmentor.io/profile/ByteSaad)  
- **GitHub:** [@ByteSaad](https://github.com/ByteSaad)
