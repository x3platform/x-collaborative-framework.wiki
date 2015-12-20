基于 jquery-file-upload 插件的上传代码示例

``` html
<div>
  <div id="files" x-dom-data-type="list">
    <div id="window-attachment-wrapper" class="window-attachment-wrapper"></div>
  </div>
  <span class="x-ui-upload-button">
    <span>Upload File</span>
    <input id="fileupload" type="file" name="fileData" multiple>
  </span>
</div>
``` 
``` javascript
$('#fileupload').fileupload({
      url: '/api/attachmentStorage.util.file.upload.aspx?clientId=' + x.dom('#session-client-id').val() + '&clientSignature=' + x.dom('#session-client-signature').val() + '&timestamp=' + x.dom('#session-timestamp').val() + '&nonce=' + x.dom('#session-nonce').val(),
      formData: {
        entityId: entityId,
        entityClassName: entityClassName,
        attachmentEntityClassName: '',
        attachmentFolder: 'bugs'
      },
      // 返回结果类型
      dataType: 'text',
      done: function(e, data)
      {
        // x.debug.log(data.result);
        x.debug.log(data.result);

        x.app.files.findAll({
          entityId: entityId,
          entityClassName: entityClassName,
          targetViewName: "window-attachment-wrapper"
        });
      },
      progressall: function(e, data)
      {
        var progress = parseInt(data.loaded / data.total * 100, 10);
        $('#progress .progress-bar').css(
            'width',
            progress + '%'
        );
      }
    })
```