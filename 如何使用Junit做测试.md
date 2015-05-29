## 错误的junit测试

~~~java
import org.junit.Test;


public class BadTest {
	@Test
	public void test() {  // 1 
		SomeClass bizObj=new SomeClass();
		bizObj.execute(); // 2 
	}
}
~~~

错误之处在于：

1. 测试方法名称过于单调，好的名称应该把测试目标表达清楚。如：`testNameCanntBeDuplicated()`, `testNormalBill()`
2. 测试方法缺少断言语句，仅仅把测试目标方法运行了一遍，没有对运行结果进行测量