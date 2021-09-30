# Notes

## 1. Change text using JavaScript

```html
<p id="p1"><i>Text will appear here</i></p>
<button onClick="change()">Change!</button>


<script>
var res_firstname = prompt("name")

function change() {
	document.getElementById("p1").innerHTML = res_firstname;
}
</script>
```
Tryit: https://www.w3schools.com/code/tryit.asp?filename=GUZ1C6SAMN7N

---
