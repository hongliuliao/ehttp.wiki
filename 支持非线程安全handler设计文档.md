1. 背景
* 当前ehttp支持的handler有两种类型, 一种是handler函数, 一种是HttpJsonHandler类, 但是这两种类型都要求是线程安全的, 虽然可以通过pthread_setspecific + threadpool.set_thread_start_cb 的方式进行线程绑定, 但是对于开发者还是有一定的开发负担, 所以, 需要支持一种线程自动绑定handler的方式, 降低使用者的开发成本.
2. 问题分析
* 解决这个问题, 我们可以先参考下业内比较成熟的springmvc的设计思想, url映射到handler时, 使用的是注解的方式, 具体的使用方式如下:
```
@Controller
public class UserController {
  
    @AutoWire
    private UserService userService;

    @GetMapping("/login")
    @ResponseBody
    public User login(HttpServletRequest request) {
        String userName = request.getParamter("userName");
        String password = request.getParamter("password");
        return userService.login(userName, password);
    }
}
```
这种方式在c++有两种问题
  * 缺少容器管理以及线程安全生态: springmvc的实例管理是基于spring的, 默认是单例模式, 而且spring中管理的实例大多是线程安全的
  * 缺少注解&反射机制: 所以, 不方便对某个类的某个函数进行url的配置
3. 解决方案1
  * 增加handler的实例管理: 使用工厂模式管理实例, 并且自动绑定到线程中, 以便实现线程安全.
  * 增加handler的函数管理: 对handler的类成员函数进行映射, 实现这个似乎需要使用C++11.
4. 解决方案2
  * 使用对象池的方式进行管理
5. 参考文档
  * https://en.cppreference.com/w/cpp/utility/functional/bind