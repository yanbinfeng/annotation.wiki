import com.renrenche.business.raptor.service.impl.DingDingServiceImpl;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class TFAspect {

    @Autowired
    DingDingServiceImpl tfLogOperateService;

    @Pointcut("@annotation(com.renrenche.business.raptor.service.annotation.TFLogAnnotation)")
    public void pointcut(){

    }

    @Around("pointcut()")
    public Object around(ProceedingJoinPoint joinPoint) throws Throwable {
       System.out.println("开始时间："+System.currentTimeMillis());
        tfLogOperateService.offlineInterface(joinPoint.getArgs().toString(),joinPoint.getArgs().toString());
        Object proceed = joinPoint.proceed();
//TODO  注入实体类并存到数据库

        return "dd";

    }
}