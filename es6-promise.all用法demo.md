<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
</head>

<body>
    <div class="container"></div>

</body>
<script>
    let promise1 = new Promise((resolved, rejected) => {

        $.ajax({
            url: "https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects",
            success: (res) => {
                $('.container').text(typeof res)
                // resolved()表示 成功，
                resolved('success1')
            },
            error: ()=>{
                rejected('err1')
            }
        });
    })


    let promise2 = new Promise((resolved, rejected) => {
        $.ajax({
            url: "https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects",
            success: () => {
                // resolved()表示 成功，
                resolved('success2')
            },
            error: ()=>{
                rejected('err2')
            }
        });
        
    })

    // [promise1,promise2]必须是两个promise对象
    Promise.all([promise1, promise2]).then((data) => {
        console.log(data)
        return data
    }).then((data)=>{
        console.log('第二个then:',data)

    }).catch((err) => {
        console.log(err)
    })

    function getTitle(data){

    }

    /** 
     * $('.container').load(res) 会出现ajax本地跨域的问题
     *  Cross origin requests are only supported for protocol schemes: http, data, chrome, chrome-extension, https.
     * 
     *  原因：由于没有在服务器环境里运行含有ajax方法的页面，而是直接通过浏览器打开（类似file:///的访问形式，即file协议）
     * 
     */




</script>

</html>