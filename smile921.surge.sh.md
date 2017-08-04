#  把玩用 canvas 画图演示之一
## Live Demo
<http://smile921.surge.sh>
## 代码

	<html>
	<head>
	<title>index</title>
	<style type="text/css">
	canvas {
		position: absolute;
		top: 0;
		left: 0;
		z-index: 0;
		width: 100%;
		height: 100%;
		pointer-events: none;
	}
	</style>
	</head>
	<body>

	<canvas width="1858" height="1012"></canvas>
	<script>
				document.addEventListener('touchmove', function (event) {
					event.preventDefault()
				})
				var canvas = document.getElementsByTagName('canvas')[0], //获取画布节点
					x = canvas.getContext('2d'),                         //画布的2d上下文
					pr = window.devicePixelRatio || 1,                   //
					w = window.innerWidth,//画布宽度
					h = window.innerHeight,//画布高度
					f = 90,
					q,
					m = Math,//数学库
					r = 0,    
					u = m.PI*2, //2pi
					vfcos = m.cos,  //cos 函数
					zfrandom = m.random //随机数函数
				canvas.width = w*pr
				canvas.height = h*pr
				x.scale(pr, pr)           //缩放当前绘图至更大或更小
				x.globalAlpha = 0.6       //设置或返回绘图的当前 alpha 或透明值
				function i(){
					x.clearRect(0,0,w,h)   // 在给定的矩形内清除指定的像素
					q=[{x:0,y:h*.7+f},{x:0,y:h*.7-f}]
					while(q[1].x<w+f) d(q[0], q[1])
				}
				function d(i,j){   
					x.beginPath()                 //起始一条路径，或重置当前路径
					x.moveTo(i.x, i.y)            //把路径移动到画布中的指定点，不创建线条
					x.lineTo(j.x, j.y)            //添加一个新点，然后在画布中创建从该点到最后指定点的线条
					var k = j.x + (zfrandom()*2-0.25)*f, // x坐标加 f乘以随机数的2倍减去0.25
						n = yTransform(j.y)                //y坐标 加 随机数的2倍减去1.1 乘以f
					x.arcTo(j.x,j.y,k,n,zfrandom()*(k-j.x > 0 ? k-j.x : j.x -k)) //化弧线
					x.lineTo(k, n)                //划线到变换后的点
					
					x.closePath()                 // 创建从当前点回到起始点的路径
					r-=u/-50                      // r + u/50
					x.fillStyle = '#'+(vfcos(r)*127+128<<16 | vfcos(r+u/3)*127+128<<8 | vfcos(r+u/3*2)*127+128).toString(16)
												  //设置或返回用于填充绘画的颜色、渐变或模式
					x.fill()                      //填充当前绘图（路径）
					q[0] = q[1]                   //起始点迭代，前移一步
					q[1] = {x:k,y:n}
					setTimeout(function(){ 
						console.log('-')
					},1000)
				}
				function yTransform(p){
					var t = p + (zfrandom()*2-1.1)*f
					return (t>h||t<0) ? yTransform(p) : t
				}
				document.onclick = i
				document.ontouchstart = i
				i()
			</script>
	</body>
	</html>

## Live Demo
<http://smile921.surge.sh>