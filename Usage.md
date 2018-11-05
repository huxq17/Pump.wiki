#### 1. Configuration
 
```
   DownloadConfig.newBuilder()
                //Set how many threads are used when downloading,default 3.
                .setThreadNum(3)
                //Set the maximum number of tasks to run, default 3.
                .setMaxRunningTaskNum(3)
                //Set whether to repeatedly download the downloaded file,default false.
                .setForceReDownload(true)
                .build();
```
Just configure it before downloading the first  task,It's best to do it in application's onCreate.
### 2.Download Task

```
 File file1 = new File(getExternalCacheDir().getAbsolutePath(), "download1.apk");
 Pump.download(url, file1.getAbsolutePath());
```
Download need url and file path。
### 3.Puase Task

```
 Pump.pause(downloadInfo);
```
See DownloadObserver and Pump.getAllDownloadList()
### 4.Resume Paused Task
```
  Pump.resume(downloadInfo);
```
See DownloadObserver and Pump.getAllDownloadList()
### 5.Stop Task
```
  Pump.stop(downloadInfo);
```
When the page is closed, call this method to stop the task if necessary.
### 5.Delete Task
```
   Pump.delete(downloadInfo);
```
### 6.Get Task List
  
```
 //Get all the download tasks
List<? extends DownloadInfo> downloadInfoList = Pump.getAllDownloadList();
//Get the completed download task
List<? extends DownloadInfo> downloadInfoList = Pump.getDownloadedList();
//Get the downloading Task
List<? extends DownloadInfo> downloadInfoList = Pump.getDownloadingList();
```
All Tasks = completed Tasks + Downloading Tasks + Waiting Tasks。
### 6.Add and remove download listeners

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
    //Add download listener
    Pump.subscribe(downloadObserver);
    //Remove download listener
    Pump.unSubscribe(downloadObserver);
```
DownloadObserver monitors all download progress，and you can use filter(DownloadInfo downloadInfo)  method to listen the special task.onProgress(int progress) method notify the progress update,you can get more download info by **DownloadObserver#getDownloadInfo()**.
### 7.DownloadInfo
|Method|Annotation|
|:-----|:-----|
| setTag(Object obj)| Set tag |
| getTag()| Get tag |
| getUrl()| Get download url |
| getFilePath()| Get download file path |
| getName()| Get download file's name|
| getProgress()| Get downlaod progress |
| getContentLength()| Get download file's length |
| getStatus()| Get download status.For more,see [DownloadInfo.Status](https://github.com/huxq17/Pump/wiki/DownloadInfo.Status)|
| getSpeed()| Get download Speed |
| getErrorCode()| Get download error infomation，For more,see [ErrorCode](https://github.com/huxq17/Pump/wiki/ErrorCode)|


