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

## 2. Use GetElementByID in php [not used]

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

## 3. Call PHP from JavaScript using POST

```javascript
let btn = document.getElementById("btn_search")
    btn.addEventListener("click", function() {
        // get input
        var search = prompt("Suche")
        console.log("SearchTerm: " + search)

        // call search function
        fetch("./doSearch.php", {
            method: "POST",
            headers: {
                "Content-Type": "application/x-www-form-urlencoded; charset=UTP-8",
            },
            body: `search=${search}`
        })
        .then((response) => response.text())
        .then((res) => (document.getElementById("result_raw").innerHTML = res));
    })
```

https://sebhastian.com/call-php-function-from-javascript/

---
