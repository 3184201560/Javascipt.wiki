创建节点
1document.write()
	Documen。Write(<span>文本标签</span>)会清空所有标签内容
2innerHTML
	Document.body.innerHTML=” <span>文本标签</span>”; 会清空所有标签内容
	加复制就不会 鉴于简单元素添加 元素多个用数组 字符有不可重复性
3createELement()
	Var div=document.createElement(‘div’);可直接设置属性 div是元素对象
 	<div age=’sd’></div>
	追加元素 
		1 ev.appendChild(div) 添加到元素最后
2
js 获取html 自定义属性 不能直接元素对象点属性 
 使用div.getAttribute(‘age’)
设置自定属性值 setAttribute(‘属性名’ ，‘属性值’)
删除属性 removeAttribute(‘属性名’)
事件注册addEventListener()iE9以上支持， attachEvent(事件名，事件处理函数)iE特有函数 IE9以下支持
	兼容处理：
	








 参数dom.addEventListener(type,listener,options)
		Type:表示监听事件类型 click 点击 blur 失焦点 load加载完成等等
		Listener:执行事件 做事情 function（）
		Options:事件冒泡 true从外往里 或 false(不写默认) 从里往外 
			

事件的三个阶段:
				一阶段：事件捕获 document>body>div
二阶段：执行当前事件
三阶段：事件冒泡阶段 只有addEventListener 才能设置冒泡事件,从里往外只执行,从外往里执行
