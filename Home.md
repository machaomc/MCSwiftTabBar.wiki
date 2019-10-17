Welcome to the MCSwiftTabBar wiki!

    pod库文件包括MCBaseController和MCTabController


    1.导入自己工程后新建自己的TabController 继承于MCTabController，并且在viewDidload方法中初始化变量才可以使用：
    
    override func viewDidLoad() {

        self.tabBarNormalImages = ["tabbarOne_normal","tabbarTwo_normal","tabbarThree_normal"]
        self.tabBarSelectImages = ["tabbarOne_selected","tabbarTwo_selected","tabbarThree_selected"]
        self.tabBarTitles = ["首页","发现","个人中心"]
        self.tabBarBigIndex = 1
        self.tabBarControolers = [UINavigationController.init(rootViewController:ViewController() ),UINavigationController.init(rootViewController:ViewController()),UINavigationController.init(rootViewController:ViewController())]
        
        super.viewDidLoad()
    }

    2.自己的项目所使用的所有UIViewController都必须继承自MCBaseController，这样才能出发显示隐藏tabBar的逻辑。实现自动切换返回。


    3.希望大家反馈问题，共同推进好用的TabBar