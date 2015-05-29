## 错误的junit测试

~~~java
import org.junit.Test;


public class BadTest {
	@Test
	public void test() {
		SomeClass bizObj=new SomeClass();
		bizObj.execute();
	}
}
~~~