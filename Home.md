// Bai 1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        let confirmAnswer = confirm('Shall we play a game?');
        let theAnswer = processConfirm(confirmAnswer);
        function processConfirm(answer){
            let result = "";
            if(answer){
                result = "Excellent. We'll play a nice game of chess";

            }else{
                result = "Maybe later then.";
            }
            return result;
        }
        alert(theAnswer)
    </script>
</body>
</html>

//Bai 2
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h2>Temperate Converter</h2>
    <p>Type a value in the Fahrenheit field to convert value to Celcius</p>
    <label for="fah">Fahrenheit</label>
    <input type ="number" id ="fah" placeholder="Fahrenheit" onchange="convertTemperate()">
    <p id="result"></p>
    <script>
        function convertTemperate(){
            let fahTemperate = document.getElementById("fah").value;
            let celTemperate = (fahTemperate -32)/1.8;
            return  document.getElementById("result").innerHTML = `Celcius: ${celTemperate}`;
        }
       
    </script>
</body>
</html>

// Bai 3
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        function findMin(arr){
            let min = arr[0];
            if (arr.length ==0){
                return -1;
            }
            for(let i = 0 ; i <= arr.length -1; i++){
                if( arr[i]< min){
                    min = arr[i]
                }
            }
            return min; 
        }
        let arr1 = [ 3, 5, 1, 8, -3, 7, 8];
        let arr2 = [ 7, 12, 6, 9, 20, 56, 89];
        let arr3 = []; 
        let arr4 = [0, 0, 0, 0, 0, 0]
        console.log(findMin(arr3))
    </script>
</body>
</html>

//Bai 4
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        function footToMeter(foot){
            let meter = 0.305 * foot;
            return meter;
        }
        function meterToFoot(meter){
            let foot = 3.279 * meter;
            return foot;
        }
        console.log(footToMeter(1.0))
        console.log(meterToFoot(20.0))
    </script>
</body>
</html>

//Bai 5
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <script>
        function isPrime(n){
            let flag = true; 
            if(n <2){
                flag = false;
            }
            for ( let i = 2; i < n ; i++){
                if( n % i == 0){
                    flag = false; 
                    break;
                }
            }
            return flag;

        }
        function listPrime(){
            let count = 0; 
            let number = 2;
            while(count < 10000){
                if(isPrime(number)){
                    document.write(number + ","); 
                    count ++;
                }
                number++
            }
        }
        listPrime()
    </script>
</body>

</html>

//Bai 6
1. Tham so 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        function total(num1, num2){
            let total;
            if(num1 > num2){
                total = alert("The first number value is bigger than the second's")
            }else{
                total= num1 + num2;
               
            }
            return total;
        }
        console.log(total(3,2))
    </script>
</body>
</html>

2. Star
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <p id="result"></p>
    <script>
        let stars = ["Polaris", "Aldebaran", "Deneb", "Vega", "Altair", "Dubhe", "Regulus"];
        let horoscopeSign = ["Ursa Minor", "Tarurus", "Cygnus", "Lyra", "Aquila", "Ursa Major", "Leo"];
        let result = document.getElementById("result")

        function checkStar(star) {
            let flag = false;
            for (let i = 0; i < stars.length; i++) {
                if (star == stars[i]) {
                    flag = true;

                }
            }
            if (flag != true) {
                alert("Can not find the star")
            }
            return flag, star;
        }

        function displayHoroscope(star1) {
          
            
            let horoscope;
            while (checkStar(star1)== true) {  
                  
                switch (star1) {
                    case 'Polaris':
                        horoscope = horoscopeSign[0];
                        break;
                    case 'Aldebaran':
                        horoscope = horoscopeSign[1];
                        break;
                    case "Deneb":
                        horoscope = horoscopeSign[2];
                        break;
                    case "Vega":
                        horoscope = horoscopeSign[3];
                        break;
                    case "Altair":
                        horoscope = horoscopeSign[4];
                        break;
                    case "Dubhe":
                        horoscope = horoscopeSign[5];
                        break;
                    case "Regulus":
                        horoscope = horoscopeSign[6];
                        break;

                }
                result.innerHTML = `The horoscope is : ${horoscope}`;
                break;

            }
        }
        let star1 = prompt("Input the star name");
        displayHoroscope(star1)
    </script>
</body>

</html>

3. Square
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        let value = +prompt("Input any number");
        function square(val){
            let square = val * val;
            return alert(square);
        }
        square(value);
    </script>
</body>
</html>

4. Area

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
   <script>
    let radius = +prompt("Input the radius");
    function area_perimeter(radius){
        let area = radius *radius * 3.14;
        let perimeter = radius *2 * 3.14;
        return alert(`Area : ${area}; Perimeter: ${perimeter}`)
    }
    area_perimeter(radius)
   </script>
</body>
</html>

5. factorial 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        let number = +prompt("Input any number");
        function factorials(number){
            let tich = 1;
            for(let i = 1; i <= number; i++){
                tich = tich * i;
            }
            return alert(`${number}! = ${tich}`)
        }
        factorials(number)
    </script>
</body>
</html>

6. checkNumber
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Check Number</title>
</head>

<body>
    <script>

        let number = +prompt("Nhập vào chỉ một kí tự");
        function checkNumber(number) {
            let numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
            let flag = false;
            for (let i = 0; i < numbers.length; i++) {
                if (number == numbers[i]) {
                    flag = true;

                    return console.log(true);
                }
            }
            if (flag != true) {
                return console.log(false);
            }

        }
        checkNumber(number)
    </script>
</body>

</html>

7. findMIn
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        function makeNumbers(){
            let numbers= [];
            let count =1;
            let so_cac_so = +prompt("Nhập vào số các số mà bạn muốn tìm Min");
            while( count <= so_cac_so){

                num = +prompt("nhập từng số cho đến hết")
                numbers.push(num);
                count++
                
            }
            return numbers;
        }
        function findMin(arr){
            let min = arr[0];
            for(let i =0 ; i < arr.length; i++){
                if(min >= arr[i]){
                    min = arr[i];
                }

            }
            return console.log(min);
        }
        findMin(makeNumbers())
    </script>
</body>
</html>

8. Integer
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>

<body>
    <script>
        let number = +prompt("Input any number")
        function isInteger(number) {
            if (number > 0 && number % 1 == 0) {
                return console.log(true);
            } else {
                return console.log(false);
            }
        }
        isInteger(number)
    </script>
</body>

</html>

9.Reveres
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script>
        let number = prompt("Input any number");
        function checkNumber(number){
            if(number %1 ==0 ){
                return true;
            }else{
                return false;
            }
        }
        function reverse(number){
            while(checkNumber(number) == true){
                let numbers=[]
                for(let i = number.length -1 ; i >= 0 ; i--){
                    numbers.push(number[i]);
                }
                let newNumber = numbers.join("")
                return console.log(newNumber);
            }
        }
        reverse(number)
    </script>
</body>
</html>

10. checkArray 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <script> 
    
    function checkNumber(letter){
        let arr= [ 2, 4, 5, 1, "h", "hello", "h"]; 
        let flag = false;
        let count = 0;
        for(let i = 0; i < arr.length; i++){
            
            if( letter == arr[i]){
                count +=1;
                flag = true;

            }
        }
        if(flag != true){
            return console.log(-1)
        }
        return console.log(count)
    }
    let number = prompt("Input any ");
    checkNumber(number);
    </script>
</body>
</html>


// Bai 7: palindrome 
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Palindrome</title>
</head>

<body>
    <script>
        let input = prompt("Check text now");
        let arr = input.split("");
        function isPalindrome(arr) {
            if (arr.length != 0 && arr.length != 1) {
                while (true) {

                    if (arr.length == 0) {
                        // alert("The text is a palindrome");
                        return true
                    } else {
                        if (arr[0] == arr[arr.length - 1]) {
                            arr.pop();
                            arr.shift();
                            console.log(arr)
                        } else {
                            //alert("The text is not a palindrome");
                            return false;
                        }
                        arr;

                    }
                }
            } else {
                alert("Please input again")
            }

        }
       console.log(isPalindrome(arr)) 
    </script>
</body>

</html>

// Bài 7
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Product</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <h2>Add New Product</h2>
    <div id="newArea">
        <input type="text" id="new_product" placeholder="New Product">
        <button type="button" onclick="addProduct()">Add</button>
    </div>
    <h2 onclick=" displayProduct()">Display All Product</h2>
    <div id="product-area">
        <p id="product-name">Product Name <span id="totalProduct">0 product</span></p>
        <table id="productList"></table>
    </div>
    <script>
        const products = [];
        function addProduct() {
            let product = document.getElementById("new_product").value;
            products.push(product);
            console.log(products)
            return products
        }
        function displayProduct() {
            let product;
            let str = "";
            let result = document.getElementById("productList");
            for (let i = 0; i < products.length; i++) {
                //let index = i;
                str += "<tr>";
                str += `<td class="name">${products[i]}</td> 
                        <td><button class="edit-btn" type ="button" onclick = "editProduct(${i})">Edit</button></td>
                        <td><button type ="button" onclick="deleteProduct(${i})">Delete</button></td>`;
                str += "</tr>";

            }
            let total = products.length;
            if (total == 0 || total == 1) {
                document.getElementById("totalProduct").innerHTML = `${total} product`;
            } else {
                document.getElementById("totalProduct").innerHTML = `${total} products`;
            }

            result.innerHTML = str;
        }
        function deleteProduct(index) {
            console.log(index)
            products.splice(index, 1);
            console.log(products)
            displayProduct();

        }
        function editProduct(index) {
            let newName = prompt("Input the new product name");
            products[index] = newName;
            displayProduct();
        }

    </script>
</body>

</html>

style sheet 
* {
    padding: 0;
    margin: 0;
    border-radius: 5px;
}

body {
    margin: 30px;
}

h2,
div,
table {
    margin-top: 20px;
}

#newArea {
    padding: 10px 20px;
    background-color: #f0f0f5;
    width: 350px;
    height: 80px;
    display: flex;
    justify-content: space-between;
    text-align: center;
    align-items: center;
}

#new_product {
    display: inline-block;
    height: 40px;
    width: 250px;
    border: solid 1px gainsboro;

}

button {
    display: inline-block;
    height: 40px;
    width: 70px;
    background-color: #4CAF50;
    outline: none;
    border: none;
    color: white;
}

#product-area {
    width: 650px;
    
}

#product-name {
    display: flex;
    justify-content: space-between;
    padding: 10px;
}

span {
    color: red;
}

table {
    padding: 10px;
    width: 100%;
}

table tr{
    padding: 20px;
}
table tr:nth-child(even) {
    background-color: #f2f2f2;
}

.name {
    width: 300px;

}

.edit-btn {
    margin-right: 75px;
}

