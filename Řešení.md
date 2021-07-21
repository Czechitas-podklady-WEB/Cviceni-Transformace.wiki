```css
/* --- styly pro houpačku --- */

.houpacka__deti {
	transform: rotate(-15deg);
	transform-origin: center 80%;
}

.houpacka:active .houpacka__deti {
	transform: rotate(15deg);
}

/* --- styly pro kočku --- */

.kocka__obrazek {
	transform-origin: center 100%;
}

.kocka:active .kocka__obrazek {
	transform: scaleY(0.95);
}
```