# 创建vue中的组件
1. 创建要创建的组文件，以.vue结尾，在js部分添加组件名称，具体如下：
<script>
	export default {
                **// 组件名称**
		**name:'banner',**
		data() {
			return {
				
			}
		},
		methods: {
			
		}
	}
</script>
2.在主界面中引入组件
<template>
	<view>
                **// 引入组件的使用**
		**<banner></banner>**
	</view>
</template>

<script>
        **// 引入要使用组件的绝对路径，相对于主文件**
	**import banner from './banner/banner.vue'**
	export default {
                **// 引入组件后的名字**
		**components:{**
				**banner : banner**
			**},**
		data() {
			return {
				
			}
		},
		methods: {
			
		}
	}
</script>
