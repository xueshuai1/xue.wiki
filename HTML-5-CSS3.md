#口
几点睡可垃圾的啦

`function getDirection($element, event) {`
    `var w = $element.width(),`
        `h = $element.height(),`
        `x = (event.pageX - $element.offset().left - (w / 2)) * (w > h ? (h / w) : 1),`
        `y = (event.pageY - $element.offset().top - (h / 2)) * (h > w ? (w / h) : 1),`
        `direction = Math.round((((Math.atan2(y, x) * (180 / Math.PI)) + 180) / 90) + 3) % 4`
 `return direction;`
`}`
##口
按时间段可拉伸到
###口
按时间段开来的按时
* 123* 123* 123