The first three steps are neccessary.Others are optional 
# Step1 Create your own recipe
In recipes.yml you can create your own recipe  
An Example ：  
![image](https://user-images.githubusercontent.com/81501225/215433215-d75e5ae5-6cab-48a9-9e52-9df66d2bd67e.png)
* "gradients"代表制作这个食谱需要的原料
* time代表制作需要的时间
* chance代表制作基础成功率
* require_level代表玩家制作所需的最小等级（当玩家等级高于这个值时，成功率会增加。在config.yml中upgrade_success_chance配置）
* require_type代表制作所需的烹饪模式（在config.yml中的mode键配置）
* rewards代表制作成功时执行的东西，包括：给予烹饪经验值，给予物品
* rewards.item.buff中配置当吃下烹饪成功后获得的物品时给与的药水buff

# 第二步 配置等级系统
在config.yml文件中  
## 2.1配置升级所需经验
![image](https://user-images.githubusercontent.com/81501225/215435112-c6fad298-0b9b-45e7-b5ea-060ff428f64e.png)
## 2.2配置“当前等级高于正在制作的食谱所需等级时”给予的额外成功率
![image](https://user-images.githubusercontent.com/81501225/215435313-45508f45-64a0-4b16-9181-6b051be74126.png)
## 2.3配置升级时，自动解锁的菜谱
![image](https://user-images.githubusercontent.com/81501225/215435476-41372deb-de95-4b16-8444-16c7ae773629.png)
* 这里的格式为 "等级:自动解锁的菜谱的键值1：自动解锁的菜谱的键值2：自动解锁的菜谱的键值3...."
* 菜谱的键值为recipe.yml中的最高级的键名，如下红框中的例子:   
![image](https://user-images.githubusercontent.com/81501225/215436002-06fe5c52-873d-4031-840b-6a10925d13c4.png)  


# 第三步 配置燃料系统
当玩家使用炼药锅进行烹饪时，至少需要1点燃料值才能烹饪。当玩家手持燃料时，右键点击锅，能增加燃料值。那么下面就在config.yml中配置燃料  
![image](https://user-images.githubusercontent.com/81501225/215437105-3e13ff4b-0078-46c2-8bca-eb46319bb650.png)  
* 这里的格式为"物品材质名:燃料值" ，表示这种材质的物品，能增加这么多的燃料值。
* 在这个例子中，一个煤炭能增加1点燃料值，而一个羽毛能增加0.1点燃料值
* 燃料值可以填小数
## 至此，必要的配置步骤已经完成了

# 扩展烹饪模式
不同的食谱需要用不同的烹饪模式来进行，否则无法做出对应的食物  
在config.yml中，配置烹饪模式的键值和展示名
![image](https://user-images.githubusercontent.com/81501225/215437918-17194a7d-2dd7-4b5d-bd4d-c4a384c30b99.png)
* 键值用于和recipes.yml中的require_type匹配
* 展示名则用于展示.

# 配置不明物体
当玩家用于烹饪的原料和烹饪模式，无法匹配到任何一个食谱，就会制作出不明物体。在config.yml配置不明物体   
![image](https://user-images.githubusercontent.com/81501225/215438458-21304e01-7fcf-4639-9961-65824b69ee1c.png)
* 其中debuff的格式为&nbsp;**药水名:等级:时间:概率**

# 配置食谱菜单中未解锁的食谱的图标
食谱菜单通过/cook menu打开。当玩家制作了某个食谱，或者升级了，就会把一些未解锁的食谱“点亮”。  
在config.yml中  
![image](https://user-images.githubusercontent.com/81501225/215439928-71a58318-2724-4629-82e1-6a0c5cdd4812.png)



