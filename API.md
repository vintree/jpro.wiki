Welcome to the jpro wiki!
#####	options
```
options: {
	time: 1000,	//执行时间
	delay: 0,	//延迟执行时间
	ease: 'ease-out',	//运动曲线
	css: {	//cssn命名
		width: '150',
		height: '150',
		'background-color': 'blue',
		opacity: 1,
		translate: ['0', 100， 0]	//位置
		rotate: [.6, 1, .6, '80deg'],	//旋转
		skew: [-15, -15],	//斜切
		scale: [2, 2],	//比例
		origin: ['30', '30']	//作用中心
	},
	lazy: true,	//懒加载模式
	normal: false	//正常模式
}

```
| arguments   | 作用  | 默认值 | 类型   | 
| ------- | :----: | :---: | ---: |
| time   | 执行时间 | 1000   |  num  |
| delay   | 延迟加载时间 | 0   |  num  |
| lazy  |  懒加载模式  |  false  |  boo |
| normal | 正常模式 | false | boo |
| css  |  css语法「参考实例」  |    |   |

「说明」

懒加载：

*	懒加载模式「true」：当对象进入视口时，开始加载
*	非懒加载模式「false」：页面进来既加载

正常模式：

*	正常模式「true」：dom在html中的位置是动画的起始位置
*	非正常模式「false」：dom在html中的位置是动画的最终位置

### _on(options, query)「动态绑定」
```
$('.parentJpro')._on(options, '.jpro');
//'.parentJpro'是'.jpro'即可，$(document)._on(options, 'jpro);
```
### _animation(options)「非动态绑定」
```
$('.jpro')._animation(options);
```
### _unOrien(orirenOptions, isLazy)「非绑定非正常，位移」
```
$('.jpro')._unOrien({
	right: 100,
	top: 100
}, true);
```
| arguments   | 作用  | 默认值 | 类型   | 
| ------- | :----: | :---: | ---: |
|orirenOptions|支持top、bottom、left、right对象|「单位」px|obj|
|isLazy	|懒加载|false|boo|


### _orien(orirenOptions, isLazy)「非绑定正常，位移」
```
$('.jpro')._orien({
	right: 100,
	top: 100
}, true);
```
方法参考_unOrien