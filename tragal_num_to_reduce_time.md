```
import java.util.Arrays;

enum WEEK{
    SAT,SUN,MON,TUE,WED,THU,FRI;


}
enum HttpMethod{
    GET,POST,PUT,DELETE,UNKNOWN;

    private static final HttpMethod[] VALUES;
    static {
        VALUES =values();
    }
    public static HttpMethod fromString(String method)
    {
        return Arrays.stream(VALUES).filter(m->m.name().equals(method)).findFirst()
                .orElse(UNKNOWN);
    }
}
public class Main {




    public static void main(String[] args) {
        System.out.println(HttpMethod.fromString("PUT"));

    }
 }
 ```
