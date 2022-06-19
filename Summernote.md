# Summernote概要
SummernoteとはオープンソースのBootstrapを使用したWYSIWYGエディタ。

### WISIWYGエディタとは
What You See Is What You Getの略。ディスプレイ画面で見たこものが、そのままHTML文書として出力できるエディターのこと。
誰でも簡単にコンテンツ編集を行える

### Summernoteを選んだ理由
* 商用利用が無料、画像アップロード機能も無料
* Bootstrapを使用しているので今回のHPと相性が良い。


# Summernote実装手順

scriptに関してはheadタグ内もしくはbodyタグ内の最下部に指定する。<br>
bodyタグの最下部だと表示されない時があるのでheadタグ内の方が良いかも(一番下のスクリプトは使用する場合)

```

    <link href="https://stackpath.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>


    <link href="https://cdn.jsdelivr.net/npm/summernote@0.8.18/dist/summernote.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/summernote@0.8.18/dist/summernote.min.js"></script>

    <script src="[folder where script is located]/[plugin script].js"></script>
```


下図のようなソースコードを用意する<br>
```
<form>
    <label for="summernote">Content:</label>
    <textarea type="text" rows="4" id="summernote" placeholder="Content" class="form-control"
              th:field="*{blogtext}" autocomplete="off" wrap="hard"></textarea>
    <button class="btn btn-primary" type="submit">Submit form</button>
</form>
```
下記のソースコードを追加(idに指定した値を$()内に記載)<br>

```
   $(document).ready(function() {
     $('#summernote').summernote();
   });
```
<br>

下図のようになる<br>

![image](https://user-images.githubusercontent.com/64123382/174466494-8e1a6410-5ff5-4c4d-84ec-bfd455ba8fe3.png)

高さや幅も指定可能<br>
```
$(document).ready(function() {
        $('#summernote').summernote({
            height:1000,
            width:800
        })
      });
```
<br>



## 画像アップロード機能


```
<script>
   $(document).ready(function() {
   $('#summernote').summernote({
       height:1000,
      //  width:100,
       callbacks: {
                //画像がアップロードされた時の動作
                onImageUpload: function(files) {
                    sendFile(files[0]);
                }
            }
   });
   function sendFile(file,editor) {
    var form_data = new FormData();
    form_data.append('file', file);
    $.ajax({
      data: form_data,
      type: "POST",
      contentType: false,
      // 画像保存用のルート設定
      url: './imageupload',
      cache: false,
      contentType: false,
      processData: false,
      }).done(function(data, textStatus, jqXHR){
        $('#summernote').summernote('insertImage', './news_image/'+file.name);
    });
   }
  });
</script>

```

callbacks関数
