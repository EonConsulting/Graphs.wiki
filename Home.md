# Welcome to the InteractiveGraphs wiki!


To view the graph which is interactive you can access it via yourdomain/ e.g http://localhost:8000/igraph and for the fixed graph its http://localhost:8000/fixed

To plot Math.sin graphs you can also can also achieve this via yourdomain/plotgraph e.g http://localhost:8000/plotgraph



# How to draw the graph 

Go to http://localhost:8000/lecturer 

In the text area write the code to draw a graph. the code should be in the following format.

     <script type="text/javascript">

           (function () {
                      var b1 = JXG.JSXGraph.initBoard('box2', {boundingbox: [-4, 2, 6, -4]});

                      // inside here write the implemantation of the function which will draw the graph.

                       })();


     </script>
     

If you dont follow the fomart the graph will not be previewed. Below is how you can draw a polygon using the text area.


      <script type="text/javascript">

             (function () {
             
                   // you can play arround with the bounding box coordinates which are in the format [x1,y1,x2,y2]
                   var b1 = JXG.JSXGraph.initBoard('box2', {boundingbox: [-4, 2, 6, -4]});
                   var p1 = b1.create('point',[0,0], {name:'X',size:4});
                   var p2 = b1.create('point',[2,-1], {name:'B',size:4});
                   var p3 = b1.create('point',[-2,-3], {name:'C',size:4});
                   var p4 = b1.create('point',[-1,-1], {name:'D',size:4});
                   var p5 = b1.create('point',[3,1], {name:'E',size:4});
                   // Note that the "style" option is optional as is the parameter "name". Next we create a polygon through these five points "A" to "E".
                  var poly = b1.create('polygon',["X","B","C","D","E"]);

                  // Of course we can also use the JavaScript objects p1 to p5: to test it comment the above var poly statement and uncoment the below code and see the same result.

                  // var poly = b1.createElement('polygon',[p1,p2,p3,p4,p5]);

                   // the below code is critical as it is the one which updates your drawing board.
                   
                   b1.update();
                    
                          })();


        </script>
        
        
        
You can save the graph to the database using the save button which is below the text area and specifying the graph name.thats it the graph is saved.

The Examples page Shows different graphs you can drow copy and paste and see how it looks like 
 


