Please find the examples of different Graph scripts 

# Example 1.  Radical Axis
        
         <script type="text/javascript">
                (function () {
         
                     // Create the radical axis line with respect to two circles
                     var board = JXG.JSXGraph.initBoard('box2', {boundingbox: [-1, 9, 9, -1], axis: true, 
                                                         showcopyright: false, shownavigation: false});
                     
                     var p1 = board.create('point', [2, 3]);
                     var p2 = board.create('point', [1, 4]);
                     var c1 = board.create('circle', [p1, p2]);
                     var p3 = board.create('point', [6, 5]);
                     var p4 = board.create('point', [8, 6]);
                     var c2 = board.create('circle', [p3, p4]);
                     var r1 = board.create('radicalaxis', [c1, c2]);
                     board.update();
                           
                         })();

         </script>

# Example 2.  Tangent


          <script type="text/javascript">
                 (function () {
                           var board = JXG.JSXGraph.initBoard('box2', {boundingbox: [-1, 9, 9, -1], axis: true, 
                                                               showcopyright: false, shownavigation: false});

                           // Create a tangent providing a glider on a function graph

                           var c1 = board.create('curve', [function(t){return t},function(t){return t*t*t;}]);
                           var g1 = board.create('glider', [0.6, 1.2, c1]);
                           var t1 = board.create('tangent', [g1]);
                           board.update();
 
                                })();

           </script>

# Example 3.  Perpendicular

          <script type="text/javascript">
                (function () {
                       var board = JXG.JSXGraph.initBoard('box2', {boundingbox: [-1, 9, 9, -1], axis: true, 
                                                           showcopyright: false, shownavigation: false});
                              
                                 // Create a perpendicular

                        var p1 = board.create('point', [0.0, 2.0]);
                        var p2 = board.create('point', [2.0, 1.0]);
                        var l1 = board.create('line', [p1, p2]);
                        var p3 = board.create('point', [3.0, 3.0]);
                        var perp1 = board.create('perpendicularsegment', [l1, p3]);
                        board.update();
                            
                            })();

         </script>


# Example 4.  Bisector Lines

           <script type="text/javascript">
                  (function () {
                         var board = JXG.JSXGraph.initBoard('box2', {boundingbox: [-1, 9, 9, -1], axis: true, 
                                                             showcopyright: false, shownavigation: false});
                         var p1 = board.create('point', [6.0, 4.0]);
                         var p2 = board.create('point', [3.0, 2.0]);
                         var p3 = board.create('point', [1.0, 7.0]);
                         var p4 = board.create('point', [3.0, 0.0]);
                         var l1 = board.create('line', [p1, p2]);
                         var l2 = board.create('line', [p3, p4]);
                         var bi1 = board.create('bisectorlines', [l1, l2]);
                         board.update();
                          
                               })();
            </script>

# Example 5.  Parabola 

          <script type="text/javascript">
                       (function () {
                            var board = JXG.JSXGraph.initBoard('box2', {boundingbox: [-5, 5, 5, -5], axis: true, 
                                                               showcopyright: false, shownavigation: false});

                               // Create a parabola by a point C and a line l.
                            
                            var A = board.create('point', [-1,4]);
                            var B = board.create('point', [-1,-4]);
                            var l = board.create('line', [A,B]);
                            var C = board.create('point', [1,1]);
                            var el = board.create('parabola',[C,l]);
                            board.update();
                                   })();
           </script>






