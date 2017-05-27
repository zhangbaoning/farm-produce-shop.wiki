= = 目录
将一级目录放在session中，因为后面需要多次使用到目录，因为一级目录和二级目录是一对多的关系，所以只在session中只保存一级目录的list就可以了。
在jsp中使用双层迭代器将所有目录显示出来
(({(({(({

            <s:iterator value="#session.all_category" var="all_category">
            <dl>
                <dt>
                    <a><s:property value="#all_category.cname"/></a>
                </dt>
                <s:iterator var="secend_category" value="#all_category.categorysecondSet">
                <dd>
                    <a><s:property value="#secend_category.csname"/> </a>
                </dd>
                </s:iterator>
            </dl>
            </s:iterator>
        </div>
}))}))}))
## ## 目录查找对应的产品
点击目录向ACTION传入一级目录和二级目录ID的两个值，如果没传入值，其值为0，可以判断点击的页数为一级或者二级目录