```java
public class Employee {
	private final int id;
	private final String name;
	private final String dept;
	
	private static class EmployeeComparator implements Comparator<Employee>{

		@Override
		public int compare(Employee o1, Employee o2) {
				int sort = o1.name.compareTo(o2.name);
				if(sort == 0){
					sort = o1.dept.compareTo(o2.dept);
					if(sort == 0){
						sort = o1.dept.compareTo(o2.dept);
					}
				}
				return sort;
		}
		
	}
	
	
	public Employee(int id, String name, String dept) {
		super();
		this.id = id;
		this.name = name;
		this.dept = dept;
	}



	public static void main(String[] args) {
		final Employee employee = new Employee(1,"ramesh","IT");
		final Employee employee1 = new Employee(3,"pramod","IT");
		final Employee employee2 = new Employee(2,"manohar","J");
		final List<Employee> employees = new ArrayList<>();
		employees.add(employee);
		employees.add(employee1);
		employees.add(employee2);
		
		for(final Employee employee3 : employees){
			System.out.println(" Before Sort by name :: " + employee3.name);
			System.out.println(" Before Sort by dept :: "+ employee3.dept);
			System.out.println(" Before Sort by id :: " + employee3.id);
			System.out.println();
		}
		
		System.out.println();
		System.out.println();
		Collections.sort(employees, new EmployeeComparator());
		
		for(final Employee employee3 : employees){
			System.out.println(" After Sort by name :: " + employee3.name);
			System.out.println(" After Sort by dept :: "+ employee3.dept);
			System.out.println(" After Sort by id :: " + employee3.id);
			System.out.println();
		}
		
		
	}
}
```
## From java 8 :
```
Comparator.comparing(Person::getFirstName)
          .thenComparing(Person::getLastName)
          .thenComparingInt(Person::getAge);
```
https://stackoverflow.com/questions/369512/how-to-compare-objects-by-multiple-fields