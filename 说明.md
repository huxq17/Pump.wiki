#### 1. 配置
 
```
   DownloadConfig.newBuilder()
                //设置下载文件时分配的线程数量，默认是3个
                .setThreadNum(3)
                //设置最多允许同时运行几个下载任务，默认是3个
                .setMaxRunningTaskNum(3)
                //设置是否重复下载已经下载完成了的文件，默认不重复下载
                .setForceReDownload(true)
                .build();
```
只要在第一次提交下载任务之前配置就可以，建议在application的onCreate里做。
### 2.提交任务

```
 File file1 = new File(getExternalCacheDir().getAbsolutePath(), "download1.apk");
 Pump.download(url, file1.getAbsolutePath());
```
download方法的参数分别是下载链接和本地存储路径。
### 3.暂停任务

```
 Pump.pause(downloadInfo);
```
downloadInfo可以是下载监听返回的，也可以是获取下载列表的数据，后面会说到
### 4.恢复暂停的任务
```
  Pump.resume(downloadInfo);
```
同上
### 5.停止任务
```
  Pump.stop(downloadInfo);
```
当页面关闭的时候，如果有需要调用这个方法停止任务
### 5.删除任务
```
   Pump.delete(downloadInfo);
```
### 6.获取任务列表
  
```
 //获取全部下载任务
List<? extends DownloadInfo> downloadInfoList = Pump.getAllDownloadList();
//获取已经完成的下载任务
List<? extends DownloadInfo> downloadInfoList = Pump.getDownloadedList();
//获取正在下载的任务
List<? extends DownloadInfo> downloadInfoList = Pump.getDownloadingList();
```
全部下载任务 = 已完成 + 正在下载 + 等待中的任务。
### 6.添加和移除下载监听

```
 DownloadObserver downloadObserver = new DownloadObserver() {
        @Override
        public boolean filter(DownloadInfo downloadInfo) {
            String filePath = downloadInfo.getFilePath();
            String url = downloadInfo.getUrl();
            return filePath.endsWith("pipixia.apk");
        }
        @Override
        public void onProgress(int progress) {
            DownloadInfo downloadInfo = getDownloadInfo();
           progressDialog.setProgress(progress);
        }

        @Override
        public void onSuccess() {
            progressDialog.dismiss();
            Toast.makeText(MainActivity.this, "Download Finished", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onFailed() {
            progressDialog.dismiss();
        }
    };
    //添加监听
    Pump.subscribe(downloadObserver);
    //移除监听
    Pump.unSubscribe(downloadObserver);
```
目前DownloadObserver是会监听所有任务的下载进度，当下载进度更新了，会先执行filter(DownloadInfo downloadInfo)过滤掉不需要接收的下载信息，默认全部接收，然后会回调onProgress(int progress)通知进度更新,progress是下载进度，如果要获得更多信息，譬如说是哪个任务，可以通过DownloadObserver#getDownloadInfo()来获取下载任务信息。

### 7.DownloadInfo
|方法|作用|
|:-----|:-----|
| setTag(Object obj)| 设置tag |
| getTag()| 获取设置的tag |
| getUrl()| 获取下载url |
| getFilePath()| 获取下载文件储存路径 |
| getName()| 获取下载文件名|
| getProgress()| 获取下载进度 |
| getContentLength()| 获取下载文件大小 |
| getStatus()| 获取下载状态，详见[DownloadInfo.Status](https://github.com/huxq17/Pump/wiki/DownloadInfo.Status)|
| getSpeed()| 获取下载速度 |
| getErrorCode()| 获取下载失败信息，详见[ErrorCode](https://github.com/huxq17/Pump/wiki/DownloadInfo.Status)| |


