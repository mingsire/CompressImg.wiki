
# 参数

`lmc(file, [options])`;
file 通过 `input:file` 得到的文件，或者直接传入图片路径

### `[options]` 这个参数允许忽略

 - `width {Number}` 图片最大不超过的宽度，默认为原图宽度，高度不设时会适应宽度。
 - `height {Number}` 同上
 - `quality {Number}` 图片压缩质量，取值 0 - 1，默认为0.7
 - `fieldName {String}` 后端接收的字段名，默认：file
返回结果

返回值是一个promise对象

### then(rst)

- `rst.formData` 后端可处理的数据
- `rst.file` **压缩后**的file对象（默认已经丢在`rst.formData`有一份了），需要注意的是如果压缩率太低的话，这个会是原始的file对象,该file对象可以直接传到后台使用。
- `rst.fileLen` 生成后的图片的大小，后端可以通过此值来校验是否传输完整
- `rst.base64`  生成后的图片base64，后端可以处理此字符串为图片，也直接用于`img.src = base64`
- `rst.base64Len` 生成后的base64的大小，后端可以通过此值来校验是否传输完整 (如果采用base64上传方式)
- `rst.origin` 也就是原始的file对象，里面存了一些原始文件的信息，例如大小，日期等。

###catch(err)

### always()

# JQuery 处理

例子中给的是原生ajax的方式，下面是JQuery上传的方式

注意！！：使用 zepto 的朋友请用 原生 或 jquery代替，在某些 android 设备下用 zepto 会出现不发送 Content-Type 导致无法上传的BUG。 

// 额外添加参数
rst.formData.append('fileLen', rst.fileLen);

$.ajax({

    url: 'http://koa-upload.coding.io', // 这个地址做了跨域处理，可以用于实际调试 
    data: rst.formData, 
    processData: false, 
    contentType: false, 
    type: 'POST',
    success: function (data) {
        alert(JSON.stringify(data));
    }
});

#图片压缩后直接替换原图片（file对象）上传【图片压缩->DataURL->Blob->File->上传】，该例子上传压缩后的图片后台不需要解析md5格式的图片，可以像正常接收File对象一样接收压缩后的File对象。


      `var file2="";
       //压缩图片
	document.getElementById("fileReceipt").onchange = function() {
	    var files = this.files;
	    $("#fileText").val(files[0].name);
	    if (files.length === 0) {
	        return;
	    }
	lmc(that.files[0], {
        width: 800
         })
        .then(function (rst) {
            var img = new Image(),
                div = document.createElement('div'),
                p = document.createElement('p'),
                sourceSize = toFixed2(that.files[0].size / 1024),
                resultSize = toFixed2(rst.fileLen / 1024),
                scale = parseInt(100 - (resultSize / sourceSize * 100));
            
            return rst;
         )};
	
	};
	
        //替换图片上传。
	var reUrl = "";
	$("#fileReceipt").fileupload({
	    url:reUrl,//文件上传地址，当然也可以直接写在input的data-url属性内
	    autoUpload : false,
	    formData : {systemflag:""},
	    add: function (e, data) {
	    	$.each(data.files, function (index, file) {
	    		var fileNameindex = file.name.lastIndexOf(".");
	    		
	    	});
	    	$("#uploadBt").click(function(){
	    		data.files[0] = file2;//替换原有File对象
	    		data.submit();
	    	})
	    },
	    done:function(e,data){
	    	var result = data.result;
	    	result=$.parseJSON(result);
	    	
	    	var id=$("#id").val();
	    	if(result.ret){
	    		
	    		$.ajax({
				    url: BOOT_PATH+"...",
				    type: 'post',
				    data: { file_name:result.data.FILE_NAME,relative_path:result.data.FILE_PATH,data:id},
				    cache: false,
				    dataType:"json",
				    async:false,
				    success: function (result) {
				    	if(result.ret){
				    		alert(result.msg);
				    		grid.reload();
				    	} 
				    },
				    error: function (jqXHR, textStatus, errorThrown) {
				        alert(jqXHR.responseText);
				    }
			    });
	    	}
	    }
	})`