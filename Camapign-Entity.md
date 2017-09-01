###SDK Campaign实体类数据说明###



字段说明：


```

private long id;

private String clickUrl;    // 点击url

private String impressionUrl;    // 展示url

private String packageName; //包名

private String iconUrl; //icon的url

private String appName; //名称

private String appDesc; //app描述

private double appScore; //app评分，可能为1位小数

private String appCategory;   //分类

private String appCategoryID;   //分类ID

private String imageUrl;    //大图

private String imageSize;   //imageUrl的图片大小

private String dataUrl;    // 点击url

private String fileMD5;    //文件MD5

private String fileSizeText;   //文件大小显示文本

private long fileSizeLong;   //文件大小long

private List<String> screenShot;   //详细图片

private String versionName;   //显示版本号

private int versionCode;   //数字版本号

private String downloadNum;   //下载数

private String developer;   //开发者

private String categoryIconURL; //分类图标


private int permissionsNum;  //需要权限数量

private List<PermissionItem> permissionList;    //详细权限列表

private List<CategoryItem> categoryList;    //分类列表
```



一个Campaign数据示例：
```
{
    "id":29915756250081,
    "impression_url":"",
    "tracking_domain":"http://track.hxczzzw.com",
    "package_name":"com.tul.tatacliq",
    "icon_url":"https://lh3.googleusercontent.com/JYBKH5kNBzvSpjMe-8kRJ5c_nciR8Kts9PZcoWHVaIaXvNSOzsDHNx1ETnB_SZEVSA4=w300",
    "appName":"Tata CLiQ: Online Shopping App",
    "appDesc":"Time for a new app? Install me now.",
    "image_size":null,
    "appScore":4,
    "image_url":"http://lh3.googleusercontent.com/15LUudu21DsDLxOGberpj4tJctUwrwcA0ToDSxBCmLecTjeRqDn2FfVG1_VWhChJlw=h900",
    "image_urls":[
        "http://lh3.googleusercontent.com/15LUudu21DsDLxOGberpj4tJctUwrwcA0ToDSxBCmLecTjeRqDn2FfVG1_VWhChJlw=h900",
        "http://lh3.googleusercontent.com/qmIYfZoW8QJuch0dON6glbjLGvtHePIwukxxQnEZgSvVDoLo7fPJk73yY0Xn7YMan_kj=h900",
        "http://lh3.googleusercontent.com/wwxO7wmgddGJPjnfeHtuuEHqKrjLnNzRDibb54B8rs5d77Un0FG9jGyG4tzEJfKBqL8=h900",
        "http://lh3.googleusercontent.com/NzNoFm6nPadLDuBzKDkUIpURdB9-d3FJmDP6eL5ywAY62nIco-UAxETP17B74QgBCw=h900",
        "http://lh3.googleusercontent.com/Lfxam27OV5QviFpHeN_MBF9Hijlt0co2h6wzswa8dnBcSjL0LlAyufRX-FnijGOKzuk=h900"
    ],
    "download_num":3000000,
    "category":"Shopping",
    "file_size":7755998,
    "file_size_text":"7MB",
    "md5":"14fb7bf6827dff91a7698aa60890ddb8",
    "ver_code":44,
    "ver_name":"5.7",
    "permissions_num":0,
    "permission_list":[

    ],
    "dataUrl":"http://d.giukzagrag.ltd/apk/com.tul.tatacliq.apk",
    "pre_click":0,
    "weight":23.963703640080883,
    "isOld":1,
    "updateTime":1504248302,
    "click_url":"http://track.hxczzzw.com/click?_type=sdk&sdk_redir=1&campid=29915756250081-9868&sub_channel=202&deviceid=b1d7070fe1fe0e4f&aff_sub=com.arrkii.sa.sdk&from_package=com.arrkii.sa.sdk&aff_sub2=&sdk=1&gaid=",
    "category_icon":"http://hotapps-res.in.meizu.com/resources/gserverinstall/upload/icon/6655d183fe4f4f6fbc102cd29d58da4a_38.Shopping_detail.png",
    "category_list":[
        {
            "category_code":"BEAUTY,DATING,SHOPPING,SOCIAL,HOUSE_AND_HOME,LIFESTYLE,",
            "category_title":"All"
        },
        {
            "category_code":"BEAUTY",
            "category_title":"Beauty"
        },
        {
            "category_code":"DATING",
            "category_title":"Dating"
        },
        {
            "category_code":"SHOPPING",
            "category_title":"Shopping"
        },
        {
            "category_code":"SOCIAL",
            "category_title":"Social"
        },
        {
            "category_code":"HOUSE_AND_HOME",
            "category_title":"House & Home"
        },
        {
            "category_code":"LIFESTYLE",
            "category_title":"Lifestyle"
        }
    ],
    "category_id":"SHOPPING"
}


```





