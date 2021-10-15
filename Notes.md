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

## 2. Use GetElementByID in php

```php
<?php   $searchTermHTML = '<p id="searchTerm" style="display: none;">Fisher</p>';
        echo $searchTermHTML; 
?>

<?php
        $domdoc = new DomDocument;
        $domdoc->validateOnParse = true;
        $domdoc->loadHTML($searchTermHTML);

        $searchTerm = $domdoc->getElementById('searchTerm')->nodeValue;
?>
```

https://coursesweb.net/php-mysql/getelementbyid-getelementsbytagname

---
