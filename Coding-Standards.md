* [Google Coding Standards](https://google.github.io/styleguide/javaguide.html)

* Strategy design pattern

   <pre> public interface Strategy {
        public int doOperation(int num1, int num2);
    } </pre>

     <pre> public class OperationAdd implements Strategy{
             @Override
             public int doOperation(int num1, int num2) {
                  return num1 + num2;
              }
            } 
     </pre>

    <pre> public class OperationSubstract implements Strategy{
            @Override
            public int doOperation(int num1, int num2) {
              return num1 - num2;
            }
          }
    </pre>

    <pre> public class Context {
       private Strategy strategy;

       public Context(Strategy strategy){
          this.strategy = strategy;
       }

       public int executeStrategy(int num1, int num2){
          return strategy.doOperation(num1, num2);
      }
   }
</pre>
