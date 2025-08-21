# logic.javaS

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>factorial</title>
</head>

<body>

    <!-- Factorial starts-->

    <h1>Factorial</h1>

    <form action="" id="form">

        <label for="num1">Give the number</label><br>
        <input type="text" id="num1"><br><br>

        <button type="submit">Submit</button>
    </form>

    <div>
        <h1 id="Result"></h1>
    </div>



    <script>

        let form= document.getElementById("form");
        form.addEventListener("submit",function(event) {
            event.preventDefault();

            let number= Number(document.getElementById("num1").value);
            let Result= document.getElementById("Result");
          
            


            let fac=1;

        for (let index = 1; index <=num1; index++) {
            fac*=index;
            
        }

        Result.innerText=fac;
        });


    </script>

<!-- Factorial ends-->


<!-- prime starts -->

<h1>Find The Prime Number.</h1>
    <form action="" id="f">
       <label for="num">Give me a Number</label> <br>
       <input type="number" id="num"  > <br>  <br>
       <button type="submit">Submit</button>
    </form>
     <h1 id="result"></h1>
    <script>

      let form = document.getElementById("f");

      form.addEventListener("submit" , function(event){
         event.preventDefault()
        let number = Number(document.getElementById("num").value);
        let res = document.getElementById("result");

      
         if(IsPrime(number)){
            res.innerText= `${number} is a Prime Number`;
         }else{
              res.innerText= `${number} is not a Prime Number`;
         }
      });

      function IsPrime(num){
        if(num < 2) { return false}  
        for(let i = 2 ; i< num ;  i++){
            if(num % i === 0){
              return false;
            }
        }
         return true;
      }


    </script>

    <!-- prime ends -->


    <!-- results starts -->
      <h1>2. Show Resut</h1>

    <form action="" id="form">
      <label for="Number1">Give the percentage number</label> <br>
      <input type="text" name="" id="Number1" /> <br /> <br>
      <button type="submit">Submit</button>
    </form>

   <div>
      <h1 id="result"></h1>
    </div>

    <script>
      let form = document.getElementById("form");
      form.addEventListener("submit", function (event) {
        event.preventDefault();
        let Number1 = Number(document.getElementById("Number1").value);
        let result = document.getElementById("result");

        if (Number1 >= 80 && Number1 <=100 ) {
            result.innerText= "A+"
        }else if(Number1 >= 70 && Number1 <=79 ) {
            result.innerText= "A"
        }else if(Number1 >= 60 && Number1 <=69){
         result.innerText= "B"
        }
        else{
           result.innerText= "Fail"
        }

      });
    </script>

    <!-- results ends -->


    <!-- largest number starts -->
     <h1>3. Show The Maximum Number</h1>  

 <form action="" id="largestNumber">
      <label for="Number1">Number1</label>
      <input type="text" name="" id="Number1" /> <br />
      <label for="Number2">Number2</label>
      <input type="text" name="" id="Number2" /> <br />
      <label for="Number3">Number3</label>
      <input type="text" name="" id="Number3" /> <br />

      <button type="submit">Submit</button>
    </form>

    <div>
      <h1 id="result"></h1>
    </div>


<script>
      let form = document.getElementById("largestNumber");
      form.addEventListener("submit", function (event) {
        event.preventDefault();
        let Number1 = Number(document.getElementById("Number1").value);

        let Number2 = Number(document.getElementById("Number2").value);

        let Number3 = Number(document.getElementById("Number3").value);

        let result = document.getElementById("result");

        if (Number1 > Number2) {
          if (Number1 > Number3) {
            result.innerText = `${Number1} is the Maximum Number among ${Number1}, ${Number2}, ${Number3}`;
          } else {
            result.innerText = `${Number3} is the Maximum Number among ${Number1}, ${Number2}, ${Number3}`;
          }
        } else if (Number2 > Number1) {
          if (Number2 > Number3) {
            result.innerText = `${Number2} is the Maximum Number among ${Number1}, ${Number2}, ${Number3}`;
          } else {
            result.innerText = `${Number3} is the Maximum Number among ${Number1}, ${Number2}, ${Number3}`;
          }
        }else{
          result.innerText = `Input the valid Number `;
        }



        
      });
    </script>

    <!-- largest number ends -->

    


</body>
</html>
