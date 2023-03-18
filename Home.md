<!DOCTYPE html>
<html>
  <head>
    <title>Incremental Tree Game</title>
  </head>
  <body>
    <h1>Incremental Tree Game</h1>
    <p>Click the button to nurture the tree and make it grow taller!</p>
    <p>Tree height: <span id="height">0</span> meters</p>
    <button id="nurture-button">Nurture tree</button>
    
    <script>
      let treeHeight = 0;
      
      const nurtureButton = document.getElementById("nurture-button");
      nurtureButton.addEventListener("click", function() {
        treeHeight += 1;
        document.getElementById("height").textContent = treeHeight;
      });
    </script>
  </body>
</html>
