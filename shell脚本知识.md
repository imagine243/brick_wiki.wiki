#shell脚本知识 

### 获取linux格式属性

#### svn的例子

	svnversion=$( svn info ${ANDROID_PATH}| grep Revision | gawk -F: '{print $2}')
	svnversion=$(echo $svnversion)