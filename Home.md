Welcome to the annotation wiki!
自定义注解


import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface TFLogAnnotation {
    String module() default "";
    String remark() default "";
    TFLogOperationType tfoperationType() default  TFLogOperationType.UNKNOWN;  //这是个枚举类，定义在同级目录下
}
