## 一、Dom 简介
- DOM是Document Object Model文档对象模型的缩写。根据W3C DOM规范,DOM是一种与浏览器，平台，语言无关的接口，使得你可以访问页面其他的标准组件
- D：文档 – html 文档 或 xml 文档
- O：对象 – document 对象的属性和方法
- M：模型     
- DOM 是针对xml(html)的基于树的API。
- DOM树:节点（node）的层次。
- DOM 把一个文档表示为一棵家谱树（父，子，兄弟）
- DOM定义了Node的接口以及许多种节点类型来表示XML节点的多个方面

## 二、节点及其类型
### 1、节点
   *  由结构图中我们可以看到，整个文档就是一个文档节点。 
   *  而每一个HMTL标签都是一个元素节点。 
   *  标签中的文字则是文本节点。 
   *  标签的属性是属性节点。 
   *  一切都是节点……
### 2、节点树
   * 节点树的概念从图中一目了然，最上面的就是“树根”了。节点之间有父子关系，祖先与子孙关系，兄妹关系。这些关系从图中也很好看出来，直接连线的就是父子关系了。而有一个父亲的就是兄妹关系…… 

## 三、Node接口的特性和方法
- （1）特性/方法      
（2）类型/返回类型     
（3）说明

- （1）nodeName      
  （2）String           
  （3）节点的名字；根据节点的类型而定义

- （1）nodeValue     
  （2）String           
  （3）节点的值；根据节点的类型而定义

- （1）nodeType     
  （2）Number   
  （3）节点的类型常量值之一

- （1）ownerDocument        
  （2）Document   
  （3）指向这个节点所属的文档


- （1）firstChild        
  （2）Node         
  （3）指向在childNodes列表中的第一个节点

- （1）lastChild               
  （2）Node           
  （3）指向在childNodes列表中的最后一个节点

- （1）childNodes       
  （2）NodeList       
  （3）所有子节点的列表

- （1）previousSibling      
  （2）Node        
  （3）指向前一个兄弟节点；如果这个节点就是第一个兄弟节点，那么该值为null

- （1）nextSibling     
  （2）Node           
  （3）指向后一个兄弟节点；如果这个节点就是最后一个兄弟节点，那么该值为null

- （1）hasChildNodes()     
  （2）Boolean       
  （3）当childNodes包含一个或多个节点时，返回真

- （1）attributes      
  （2）NamedNodeMap     
  （3）包含了代表一个元素的特性的Attr对象；仅用于Element节点

- （1）appendChild(node)      
  （2）Node          
  （3）将node添加到childNodes的末尾

- （1）removeChild(node)      
  （2）Node             
  （3）从childNodes中删除node

- （1）replaceChild(newnode, oldnode)       
  （2）Node         
  （3）将childNodes中的oldnode替换成newnode

- （1）insertBefore(newnode, refnode)         
  （2）Node         
  （3）在childNodes中的refnode之前插入newnode



