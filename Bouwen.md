## Bouwen
```html
    <div class="sidebar">
        <a href="Afbeeldingen.html"><i class="fa fa-fw fa-photo"></i> Afbeeldingen</a>
        <a href="Bediening.html"><i class="fa fa-fw fa-keyboard-o"></i> Bediening</a>
        <a href="Formulieren.html"><i class="fa fa-fw fa-user"></i> Formulieren</a>
        <a href="Media.html"><i class="fa fa-fw fa-file-image-o"></i> Media</a>
        <a href="Navigatie.html"><i class="fa fa-fw fa-mouse-pointer"></i> Navigatie</a>
        <a href="Ontwerp.html"><i class="fa fa-fw fa-paint-brush"></i> Ontwerp</a>
        <a href="Teksten.html"><i class="fa fa-fw fa-book"></i> Teksten</a>
    </div>
```
```css
.sidebar {
  height: 100%;
  width: 200px;
  position: fixed;
  z-index: 1;
  top: 0;
  left: 0;
  background-color: #b9005f;
  overflow-x: hidden;
  padding-top: 16px;
}

.sidebar a {
  padding: 6px 16px 12px 16px;
  text-decoration: none;
  font-size: 20px;
  color: #ffffff;
  display: block;
}

.sidebar a:hover {
  color: #ffc2e2;
}
```