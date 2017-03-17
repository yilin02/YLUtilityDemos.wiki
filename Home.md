【面试】
   【面试题】
	注.普通面试题是广度，搜索 BAT 面试题是广度 + 深度
	/* 暂时先不总结
	 http://www.jianshu.com/p/5d2163640e26			 //  iOS, 面试必看, 最全梳理
	 http://www.yidianzixun.com/n/0AqmpJRH				 //  iOS 面试题汇总（中英文）
	 http://blog.5ibc.net/p/14178.html
	 http://bbs.mobiletrain.org/thread-41310-1-1.html
	 http://blog.csdn.net/itianyi/article/details/21396075		//  百度面试

	*/

   【经验】
      http://blog.csdn.net/hitwhylz/article/details/45271585  
      http://blog.sunnyxx.com/2015/07/04/ios-interview/
      
      http://www.jianshu.com/p/5adb536fd32b			 //  iOS开发如何快速成长?
      http://blog.csdn.net/mengtnt/article/details/6774063	 //  项目经理问：为什么总是只有我在加班 – 挂包袱现象	 
      http://www.huangyibiao.com/archives/694#0-tsina-1-9631-397232819ff9a47a7b7e80a40613cfe1  // 优酷的面试
 
   【人物】
	文顶顶 ，KenshinCui ，容志芳，张兴业, 叶孤城

   【去哪儿】
      1. mutable 和immutable 的区别
          一个可改变，一个不可改变
	  http://blog.csdn.net/brucexu1978/article/details/43669481

      2. object - c的类可以多重继承么？可以实现多个接口么？
          答案：Object-c 的类不可以多重继承；可以实现多个接口，通过实现多个接口可以完成C++的多重继承；
	  #1.伪继承 # // NSObject中methodSignatureForSelector、forwardInvocation两个消息方法
          #2.委托# 
	  #3.category #
	  http://www.cnblogs.com/fkdd/archive/2012/03/14/2396284.html
	  http://justsee.iteye.com/blog/1931346						//  NSObject中methodSignatureForSelector、forwardInvocation两个消息方法
	  http://www.tuicool.com/articles/6RZ7buJ					// 利用OC的消息转发机制实现多重代理 [note: 图不错] [resolveInstanceMethod ] [forwardingTargetForSelector]
	  http://www.cnblogs.com/biosli/p/NSObject_inherit_2.html		//  [resolveInstanceMethod ] [forwardingTargetForSelector]   
          
	  注.消息转发机制 似乎都未改变 SEL 的名称，只是加了 IMP 实现或者换了 taget 而已。
	 
 
      3. category 是什么？重写一个类的方式用继承好还是分类好？为什么？
          category 是类别，一般情况用分类好，用 Category 去重写类的方法，仅对本类有效，不会影响到其他类与原有类的关系。  
	  要注意类目里和原来类的方法如果重名，就会覆盖掉原来类的方法 （也不是覆盖，只是排在了前面），分类的优先级最高。
          http://tech.meituan.com/DiveIntoCategory.html

      4. OC 内存管理的三种方式
          Objective-C提供了三种内存管理方式：
	    1)manual reference counting（MRC，手动管理)
	    2)automatic reference counting（ARC，自动引用计数）
	    3)garbage collection(GC,垃圾回收).OS X 10.8(山狮)被废弃,使用ARC
	       http://www.jianshu.com/p/bab14c447aaf
	       注：指针赋值不会让引用计数+1 ，但对象.属性会加+1，因为会调用set呀！
	       【delegate 循环引用】对象 a 通过 retain 获取了 UITableView 对象 b 的所有权，这个 UITableView 对象 b 的delegate又是a，如果这个 delegate 是 retain 方式的，那基本上就没有机会释放这两个对象了
	       【block 循环引用】http://blog.csdn.net/zhangao0086/article/details/38273239
				       http://blog.csdn.net/fengsh998/article/details/38090205
				       http://blog.csdn.net/wildfireli/article/details/22063001
		  #1. _NSConcreteGlobalBlock 2. _NSConcreteStackBlock 3. _NSConcreteMallocBlock#
               【NSTimer 循环引用】 http://www.jianshu.com/p/1dbd7a228a22
	       【c++ boost 指针】http://blog.csdn.net/xt_xiaotian/article/details/5714477#comments   // boost::shared_array, boost::weak_ptr

      5. 检测代码和内存检测工具  
         【 添加异常断点】点击左下角的“+”按钮，选择Add Exception  http://blog.csdn.net/wu_shu_jun/article/details/9045911
         【内存检测】我们打开XCode的选项：“NSZombieEnabled”  http://blog.csdn.net/totogo2010/article/details/8233565
			  XCode的Analyze就能分析到哪里有内存泄露，使用Instruments的leaks工具	
     
      6.  iOS 中其实目前有 多线程方案，分别是什么？
         •Pthreads  
                 // 创建一个线程并自动执行
		  pthread_create(&thread, NULL, start, NULL);    【几乎不用了】
	 •NSThread
	    // 创建
		NSThread *thread = [[NSThread alloc]  initWithTarget:self selector:@selector(run:) object:nil];
	   // 启动
               [thread start];
	    注：用的也不多

	 •GCD 
	          dispatch_queue_t queue = dispatch_get_main_queue(); 串行，主动列
		  dispatch queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRORITY_DEFAULT, 0) 并行
		  dispatch_async(queue, block); 异步
		  dispatch_sync(queue, block);   同步
		  http://www.blogjava.net/qileilove/archive/2014/08/01/416431.html
		  http://www.cnblogs.com/stoic/archive/2012/09/25/2785184.html	
		  http://blog.sina.com.cn/s/blog_626e5d690102uwxx.html
		  http://www.cnblogs.com/wendingding/p/3806821.html
		  http://www.cnblogs.com/wendingding/p/3807265.html
	
	 •NSOperation & NSOperationQueue   （文顶顶 ，KenshinCui ，容志芳）
	         http://blog.csdn.net/totogo2010/article/details/8013316
		  
		 http://www.cnblogs.com/wendingding/p/3809150.html
		 http://www.cnblogs.com/wendingding/p/3811121.html  【自定义】
		 http://bj007.blog.51cto.com/1701577/411181/   【自定义】

		 （1）NSInvocationOperation 
			   NSInvocationOperation *operation=[[NSInvocationOperation alloc]initWithTarget:self selector:@selector(test) object:nil];
			  //执行操作
			  [operation start];
                       【在主线程中执行】

	        （2）NSBlockOperation
                       //创建NSBlockOperation操作对象
		          NSBlockOperation *operation=[NSBlockOperation blockOperationWithBlock:^{
		       //......
		        }];
    
		      //添加操作
		       [operation addExecutionBlock:^{
			 //....
		       }];
                        
			
                      队列中依赖：queue
		        [operationB addDependency:operationA]; // 操作B依赖于操作,  A---->B
                      
		          //监听操作的执行完毕
			   operation.completionBlock=^{
			  //.....下载图片后继续进行的操作
			   NSLog(@"--接着下载第二张图片--");
		    };

		（3）自定义子类继承NSOperation,实现内部相应的⽅法
		       注： 自定义线程，线程里面是有main 函数的呀！
                      

       7. iOS 回到主线程中执行代码，方法是什么？
	      //1.获取主队列
	      dispatch_queue_t queue = dispatch_get_main_queue();
	      //2.把任务添加到主队列中执行
	      dispatch_async(queue, ^{
		 NSLog(@"使用异步函数执行主队列中的任务1--%@",[NSThread currentThread]);
	      });

       8. iOS 延时执行代码，方法又是什么?
           ① performSelector:withObject:afterDelay:
	       [self performSelector:@selector(delNotification:) withObject:@"name" afterDelay:5.0f]
               http://bbs.9ria.com/thread-235688-1-1.html

           ② 第一种：
		[UIView animateWithDuration:3 delay:3 options:1 animations:^{
		self.btn.transform = CGAffineTransformMakeTranslation(300, 400);
		 } completion:^(BOOL finished) 
		 {
		  NSLog(@"view animation结束");
		 }]; // 不会阻塞线程，animations  block中的代码对于是支持 animation 的代码，才会有延时效果，
		 对于不支持 animation 的代码则不会有延时效果
	    第二种：
		[NSThread sleepForTimeInterval:3]; // 阻塞线程，浪费性能 ，一般不推荐用
	    第三种：最常用
		 dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(3 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
       
		  }); // 定制了延时执行的任务，不会阻塞线程，效率较高（推荐使用）
  
	    第四种：
		[self performSelector:@selector(test) withObject:nil afterDelay:3]; // 不阻塞线程
     
       9. OC 中 notification 的用法？
	   http://www.cnblogs.com/kenshincui/p/4168532.html
	   http://blog.csdn.net/xdrt81y/article/details/28436665
           http://blog.csdn.net/dqjyong/article/details/7678108#comments
	   http://www.cocoachina.com/ios/20150316/11335.html
	NSNotificationCenter
	 1 基本用法
	    创建一个通知对象
            [NSNotification notificationWithName:   object:self    userInfo:
	    
           添加观察（可能很多页面）
	    addObserver:selector:name:object:
	     [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(changeIntlCode:) name:NOTIFICATION_SUCCESS_SELECT_INTLCODE object:nil];
	
          发出通知（可能只有一个页面）
             [[NSNotificationCenter defaultCenter]  postNotificationName:NOTIFICATION_SUCCESS_SELECT_INTLCODE object:nil userInfo:[NSDictionary dictionaryWithObject:model forKey:@"selectedIntlCodeModel"]];

           在 dealloc中移除监听
             [[NSNotificationCenter defaultCenter] removeObserver:self name:NOTIFICATION_SUCCESS_SELECT_INTLCODE object:nil];
              
	UILocalNotification
	 本地通知：
	  1.创建 UILocalNotification。 
	  2.设置处理通知的时间 fireDate。 
	  3.配置通知的内容：通知主体、通知声音、图标数字等。 
	  4.配置通知传递的自定义数据参数 userInfo（这一步可选）。 
	  5.调用通知，可以使用 scheduleLocalNotification: 按计划调度一个通知，也可以使用 presentLocalNotificationNow立即调用通知。
	
	 RemoteNotifications
	 推送通知：
	  1.应用服务提供商从服务器端把要发送的消息和设备令牌（device token）发送给苹果的消息推送服务器 APNs。
	  2. APNs 根据设备令牌在已注册的设备（iPhone、iPad、iTouch、mac等）查找对应的设备，将消息发送给相应的设备。
	  3.客户端设备接将接收到的消息传递给相应的应用程序，应用程序根据用户设置弹出通知消息。
	   
	   1.应用程序注册 APNs 推送消息。
	   2.iOS 从 APNs 接收 device token，在应用程序获取 device token。
	   3.iOS 应用将 device token 发送给应用程序提供商，告诉服务器端当前设备允许接收消息。
	   4.应用程序提供商在服务器端根据前面发送过来的 device token 组织信息发送给 APNs。
	   5.APNs 根据消息中的 device token 查找已注册的设备推送消息。

	   注：第三步就是服务器端发送消息，如果要给 APNs 发送消息就必须按照 Apple 的标准消息格式组织消息内容
		有开源库 Push Sharp
	
       10. OC中，kvc 和 kvo 是什么？
	     http://ios.jobbole.com/84192/
	     http://www.cnblogs.com/kenshincui/p/3871178.html
	     http://www.cnblogs.com/wendingding/p/3751279.html
	     http://www.cnblogs.com/stoic/archive/2012/07/20/2601315.html
	     KVC也就是key-value-coding     动态特性，例如动态类型、动态加载、动态绑定等
                [person1 setValue:@"Kenshin" forKey:@"name"];
		[person1 setValue:account1 forKeyPath:@"account"];;//注意即使一个私有变量仍然可以访问
	   
	   KVO:Key Value Observing 
	   1. 注册指定 key 路径的监听器： addObserver: forKeyPath: options:  context:
	   2. 删除指定 key 路径的监听器： removeObserver: forKeyPath、removeObserver: forKeyPath: context:
	   3. 回调监听：
	   
	   使用步骤:
                  1.通过 addObserver: forKeyPath: options: context:为被监听对象（它通常是数据模型）注册监听器
		  2.重写监听器的 observeValueForKeyPath: ofObject: change: context:方法


       11. #import  #include 是什么 ？@class 呢？
            http://www.cnblogs.com/jqyp/archive/2012/01/13/2321707.html
	    http://www.itnose.net/detail/6166995.html
	    @class一般用于头文件中需要声明该类的某个实例变量的时候用到，在m文件中还需要使用#import
	    而#improt比起#include的好处就是不会引起重复包含
            
	    注：@class 一般在头文件！

       12. 为什么说 OC是动态运行语言？
           1. 动态类型:（如 id 对象） 
	   2. 动态绑定:关键词 @selector/SEL 即可 ,函数地址
	   3. 动态加载：根据需求加载所需要的资源
	   4. 多态： 主要是将数据类型的确定由编译时，推迟到了运行时。这个问题其实浅涉及到两个概念，运行时和多态。
	      简单来说，运行时机制使我们直到运行时才去决定一个对象的类别，以及调用该类别对象指定方法。
                多态：不同对象以自己的方式响应相同的消息的能力叫做多态
       13. 简述下 ios MVC 模式， mvvm 又是什么？
            http://mobile.51cto.com/iphone-475071.htm

            MVC:
	                KVO        user interaction
	           M ------->C<--------   V
		      <-------   --------->
		         OWNS    owns
	
	    http://www.tuicool.com/articles/zQVn63y
            
	    MVVM:
	      在 iOS 上使用 MVVM 的动机,就是让它能减少 View Controller 的复杂性并使得表示逻辑更易于测试
	        VIEW,VIEW CONTROLLER --------VIEW MODEL ---- MODEL
	

       14.- (void)setage:(int)newAge
		{ self.age = newAge;}     
		【进入了死循环】
	
       15. 两个数组a，b合并成有序数组？
             ① 两个指针 i，j 创建C数组
	     ② 两个指针 i，j 不创建C数组 ，以A为C数组，从后往前或者从前往后都行
       16. 墙之间的水坑能够装多少水 http://blog.jobbole.com/50705/     
             注：第二大 与最大是 关键。可以一次遍历，也可以分治。

【盒子鱼英语】
	1.常用设计模式以及应用场景
            http://www.mamicode.com/info-detail-599512.html	// iOS开发中常用的几种设计模式
	    1. 代理模式 tableView delegate  2. 观察者模式 notification kvo  3. MVC 模式
	    4. 单例模式 UIApplication 5. 工厂模式 NSNumber 、 NSString 、 NSArray 等是类簇  6. 策略模式 NSArray的sortedArrayUsingSelector

	2.面向对象设计的原则
	http://www.cnblogs.com/sunflower627/p/4718702.html	//  面向对象设计七大原则
	   1. 单一职责原则  2. 依赖倒置原则  3. 接口隔离原则 4.开闭原则  5. 组合/聚合复用原则
	   注. 可参照第一个问题，设计模式里面用到了

	3.assign weak __block __weak 区别
	   略

	4.分类的作用，分类可能的问题。什么是类扩展。
	    http://tech.meituan.com/DiveIntoCategory.html		//  深入理解Objective-C：Category
	    extension 在编译期决议，它就是类的一部分. extension 可以添加实例变量，而category是无法添加实例变量
	
	5.instancetype 和 id 的异同
          http://www.cnblogs.com/heri/p/4583592.html			// instancetype 和 id 的区别，objective-c
          instancetype 的作用，instancetype 可以返回和方法所在类相同类型的对象
           相同点：作为方法的返回类型  不同点：id只能返回未知类型的对象。instancetype只能作为返回值，id可以作为参数.

	6. NSArray 和 NSMutableArray 做属性时，分别用什么修饰？
            http://www.cnblogs.com/walkerwang/p/3571865.html	// 给 NSMutableArray 添加 copy 属性就变成了 NSArray
	    NSArray - strong ; NSMutableArray - weak 
	    
	7.为什么其他语言叫函数调用，object - C 里是给对象发消息？
	  http://www.jianshu.com/p/3d27018027fd
	  http://www.jianshu.com/p/620022378e97
	  在java中，类和方法在编译期就绑定在一起, 在OC中，方法调用是向类发送消息,如[bady cry]在运行时会转换成objc_msgSend(bady,cry), 向对象发送消息时根据isa指针找到类，在根据类的调度表查找方法，没找到方法则在父类中查找直至基类，如果始终没有找到返回nil ,Objective-C 的 Runtime 铸就了它动态语言的特性。Objc Runtime使得 C 具有了面向对象能力，在程序运行时创建，检查，修改类、对象和它们的方法。可以使用 runtime 的一系列方法实现。

          注. 看 runtime
	8. iOS 数据持久化方案？
             [NSUserDefaults]   [NSCoder / NSKeyedArchiver]   [sqlite]  [FMDB]  [coreData]  [MagicalRecord]

	  注. 看数据持久化部分

	9. retain Cycle 的例子？
            NSTimer block delegate 

	10. UIView 和 CALayer 是啥关系？
	    http://www.jianshu.com/p/606b85855ce7		// UIView 和 CALayer 是啥关系？
	    http://www.jianshu.com/p/079e5cf0f014		// 详解 CALayer 和 UIView 的区别和联系 
	    Simply speaking,UIView inherit from NSResponder,handle events from users, contains CALayer,which inherit from NSObject,mainly focus on rendering,animation etc.
	    两者都有树状层级结构,View可以接受并处理事件，而 Layer 不可以	

	11. UIViewController 中的 loadView 是什么作用？
	    http://www.cnblogs.com/tangbinblog/p/4133341.html		// 关于UIViewController 中的loadView 什么时候会调用
	    http://blog.csdn.net/q199109106q/article/details/8614044	//  loadView、viewDidLoad及viewDidUnload的关系
	  1.第一次访问UIViewController的view时，view为nil，然后就会调用loadView方法创建view 
	  2.view创建完毕后会调用viewDidLoad方法进行界面元素的初始化
	  3.当内存警告时，系统可能会释放UIViewController的view，将view赋值为nil，并且调用viewDidUnload方法
	  4.当再次访问UIViewController的view时，view已经在3中被赋值为nil，所以又会调用loadView方法重新创建view
	  5.view被重新创建完毕后，还是会调用viewDidLoad方法进行界面元素的初始化
	
	12. 看过的经典图书？
	   略