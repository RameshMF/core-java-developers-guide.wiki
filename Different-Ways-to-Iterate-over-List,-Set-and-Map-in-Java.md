### Different ways to iterate over an ArrayList Examples

```java
import java.util.Arrays;
import java.util.Iterator;
import java.util.List;

/**
 * @author MemoryNotFound.com
 */
public class ListIterateProgram {

    public static void main(String... args){

        List<String> colors = Arrays.asList("red", "orange", "yellow", "green", "blue", "indigo", "violet");

        // Basic loop
        for (int i = 0; i < colors.size(); i++){
            String color = colors.get(i);
            printColor(color);
        }

        // Enhanced for loop
        for (String color : colors) {
            printColor(color);
        }

        // Basic loop with iterator
        for (Iterator<String> it = colors.iterator(); it.hasNext(); ){
            String color = it.next();
            printColor(color);
        }

        // Iterator with while loop
        Iterator<String> it = colors.iterator();
        while (it.hasNext()){
            String color = it.next();
            printColor(color);
        }

        // JDK 8 streaming example lambda expression
        colors.stream().forEach(color -> printColor(color));

        // JDK 8 streaming example method reference
        colors.stream().forEach(ListIterateProgram::printColor);

        // JDK 8 for each with lambda
        colors.forEach(color -> printColor(color));

        // JDK 8 for each
        colors.forEach(ListIterateProgram::printColor);
    }

    private static void printColor(String color){
        System.out.println("color: " + color);
    }

}
```
### Different Ways to Iterate over a Set Examples

```java
import java.util.HashSet;
import java.util.Iterator;
import java.util.Set;

/**
 * @author MemoryNotFound.com
 */
public class SetIterateProgram {

    public static void main(String... args){

        Set<String> cars = new HashSet<String>();
        cars.add("DeLorean DMC-12 1982");
        cars.add("corvette stingray 1960");
        cars.add("mustang fastback 1967");

        // Enhanced for loop
        for (String car : cars){
            carPrinter(car);
        }

        // Basic loop with iterator
        for(Iterator<String> it = cars.iterator();it.hasNext();)  {
            carPrinter(it.next());
        }

        // While loop with iterator
        Iterator<String> it = cars.iterator();
        while(it.hasNext()){
            String car = it.next();
            carPrinter(car);
        }

        // JDK 8 streaming example lambda expression
        cars.stream().forEach(color -> carPrinter(color));

        // JDK 8 streaming example method reference
        cars.stream().forEach(SetIterateProgram::carPrinter);

        // JDK 8 for each with lambda
        cars.forEach(color -> carPrinter(color));

        // JDK 8 for each
        cars.forEach(SetIterateProgram::carPrinter);

    }

    private static void carPrinter(String car){
        System.out.println(car);
    }

}
```
### Different Ways to Iterate over a Map Examples
```java
import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;

public class MapIterateProgram {

    public static void main(String... args){

        Map<Integer, String> beers = new HashMap<Integer, String>();
        beers.put(1, "La Chouffe");
        beers.put(2, "Stella Artois");
        beers.put(3, "Jupiler");
        beers.put(4, "Westmalle Tripel");

        // Using iterator
        Iterator it = beers.entrySet().iterator();
        while (it.hasNext()){
            Map.Entry<Integer, String> beer = (Map.Entry)it.next();
            beerPrinter(beer.getKey(), beer.getValue());
        }

        // Enhanced for loop
        for (Map.Entry<Integer, String> beer : beers.entrySet()) {
            beerPrinter(beer.getKey(), beer.getValue());
        }

        // JDK 8 for each with lambda
        beers.forEach((k, v) -> beerPrinter(k, v));

        // JDK 8 for each
        beers.forEach(MapIterateProgram::beerPrinter);

    }

    private static void beerPrinter(Integer number, String brand){
        System.out.println("favorite beer nr: " + number + " is " + brand);
    }

}
```