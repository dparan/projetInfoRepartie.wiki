# Code Snippets

## Image2Base64String
```java
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.Base64;

public class App {
    public static void main(String[] args) throws Exception {
        byte[] fileContent = Files.readAllBytes(Paths.get("test.jpg"));
        String encodedString = Base64.getEncoder().encodeToString(fileContent);
        System.out.println(encodedString);
    }
}
```
