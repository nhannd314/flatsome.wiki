Theo yêu cầu của một số bạn mình viết tut chia sẻ cách xây dựng mega menu trong flatsome. Công việc của mình khá bận nên mình chỉ viết được ngắn gọn, hy vọng các bạn có thể bổ sung hoàn thiện và chia sẻ giúp mình. Cám ơn mọi người!
Trong phần custom mega menu mình có sử dụng thêm plugin menu image, mình có edit code plugin này để phù hợp hơn. Link download plugin:
http://www.mediafire.com/file/13cu6cinh0k4tl0/menu-image.zip
Mình chưa có thời gian để tách code plugin này add vào theme luôn, code cũng khá đơn giản, bạn nào rảnh có thể hỗ trợ rồi chia sẻ với mọi người.
Phần edit trong theme mọi người xem ở Git
Phần CSS và JS cho Mega menu mình viết trong Customize của theme cho tiện chỉnh sửa.
1. CSS:

`/** mega menu */`

`#wide-nav > .flex-row > .flex-left {`
    `width: 25%;`
    `min-width: 245px;`
    `margin-right: 15px;`
`}`
`#mega-menu-wrap {`
    `width: 100%;`
    `background: #1d71ab;`
    `position: relative;`
`}`
`#mega-menu-title {`
    `padding: 10px 0 10px 15px;`
    `font-size: 15px;`
    `font-family: "Roboto Condensed", sans-serif;`
    `font-weight: 700;`
    `color: #fff;`
    `cursor: pointer`
`}`
`#mega-menu-title i {`
    `margin-right: 9px`
`}`
`#mega_menu {`
    `position: absolute;`
    `top: 100%;`
    `margin-top: 20px;`
    `left: 0;`
    `width: 100%;`
    `border: 1px solid #ddd;`
    `padding: 0;`
    `background: #fff;`
    `display: none`
`}`
`#header.header.has-sticky .header-wrapper.stuck #mega_menu {`
    `margin-top: 0;`
`}`
`body.home #mega_menu { display: block }`
`#mega_menu > li {`
    `position: relative;`
    `z-index: 8`
`}`
`#mega_menu li a {`
    `padding: 7px 15px;`
    `display: block;`
`font-size: 14px`
`}`
`#mega_menu > li > a:after {`
    `content: "\f105";`
    `font-family: FontAwesome;`
    `float: right`
`}`
`#mega_menu>li>a{`
`position:relative; padding-left:40px`
`}`
`#mega_menu > li > a > img {`
`position:absolute;top:8px;left:8px`
`}`
`#mega_menu > li:hover > a {background: #f5f5f5 }`
`#mega_menu li > .toggle {`
    `display: none`
`}`
`#mega_menu > li > ul.sub-menu {`
    `position: absolute;`
    `top: -1px;`
    `left: 100%;`
    `background: #fff;`
    `width: 201%;min-height: 334px;`
    `margin: 0;`
    `padding: 0;`
`border: 1px solid #ccc;`
    `box-shadow: 0 6px 12px rgba(0, 0, 0, .175)`
`}`
`#mega_menu ul.sub-menu > li > a { width: 50%}`
`#mega_menu ul.sub-menu > li:hover > a {`
`background: #f5f5f5 }`
`#mega_menu ul.sub-menu li a, #mega_menu > li:hover > ul.sub-menu {`
    `display: block`
`}`
`#header.header.has-sticky .header-wrapper.stuck #mega_menu:not(.active) {`
    `display: none`
`}`
`#header.header #mega_menu.active {`
    `display: block`
`}`
`/** menu image */`
`#mega_menu > li > .menu-image {`
    `position: absolute;`
    `left: 100%;`
    `top: 0px;`
    `display: none;`
    `width: 200%;`
    `background: #fff;`
    `text-align: right;`
`}`
`#mega_menu > li > .menu-image > img {`
    `position: relative;`
    `z-index: 1;`
`max-width: 49%;max-height: 330px;`
    `margin-top: 1px;`
`}`
`#mega_menu > li:hover > .menu-image, #mega_menu > li:hover > ul.sub-menu {`
    `display: block`
`}`
`#mega_menu > li:hover > ul.sub-menu:before {`
    `content: "";`
    `background: 0 0;`
    `position: absolute;`
    `top: -1px;`
    `bottom: 0;`
    `width: 15px;`
    `left: -15px`
`}`
`#mega_menu ul.sub-menu > li {`
    `position: relative`
`}`
`#mega_menu ul.sub-menu > li > .menu-image {`
    `position: absolute;`
    `top: 0;`
    `right: 0;`
    `width: 50%; min-height: 240px; background: #fff;`
    `text-align: right;`
    `display: none;`
    `z-index: 2`
`}`
`#mega_menu ul.sub-menu > li > .menu-image > img { width: 100% }`
`#mega_menu ul.sub-menu > li:hover > .menu-image {`
    `display: block`
`}`

2. JS:
<script>
jQuery(document).ready(function () {
    jQuery("#mega-menu-title").click(function () {
        jQuery("#mega_menu").toggleClass("active")
    }), jQuery("body").click(function (e) {
        var i = jQuery(e.target);
        "mega-menu-title" != i.attr("id") && jQuery("#mega_menu.active").removeClass("active")
    }), jQuery("#mega_menu>li").each(function (e) {
        jQuery(this).children(".sub-menu").css("margin-top", 37 * -e + "px"), jQuery(this).children(".menu-image").css("margin-top", 37 * -e + "px"), jQuery(this).find("li").each(function (e) {
            jQuery(this).children(".menu-image").css("margin-top", 36 * -e + "px")
        })
    })
});
</script>

** Mình custom lại theo yêu cầu của khách, làm nhanh nên có thể không chuẩn, hoặc không phù hợp với một số người, mọi người có thể góp ý, bổ sung để hoàn thiện hơn. Thân ái!