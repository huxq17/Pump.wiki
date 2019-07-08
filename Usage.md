#### Configuration
 
```
DownloadConfig.newBuilder(getApplicationContext())
     //Set the maximum number of tasks to run, default 3.
     .setMaxRunningTaskNum(3)
     .build();
```
Just configure it before downloading the first  task,It's best to do it in application's onCreate.
### Download Task

```
 File file1 = new File(getExternalCacheDir().getAbsolutePath(), "download1.apk");
 Pump.newRequest(url5, file1 .getAbsolutePath())
      //Optionally,Set whether to repeatedly download the downloaded file,default false.
      .forceReDownload(true)
      //Optionally,Set how many threads are used when downloading,default 3.
      .threadNum(3)
      //Tag download task, can use {@link Pump#getDownloadListByTag(String)} to get download list
      //filter by tag,and use {@link DownloadInfo#getTag()} to get tag.
      .tag("tag this download task.")
      .submit();
```
Download need url and file path。
### Puase Task

```
 Pump.pause(downloadInfo);
```
See [DownloadListener](https://github.com/huxq17/Pump/wiki/DownloadListener#getDownloadInfo) and [Get Task List](https://github.com/huxq17/Pump/wiki/Usage#get-task-list)
### Resume Paused Task
```
  Pump.resume(downloadInfo);
```
See [DownloadListener](https://github.com/huxq17/Pump/wiki/DownloadListener#getDownloadInfo) and [Get Task List](https://github.com/huxq17/Pump/wiki/Usage#get-task-list)
### Stop Task
```
  Pump.stop(downloadInfo);
```
When the page is closed, call this method to stop the task if necessary.
### Delete Task
```
   //delete task by tag.
   Pump.delete("tag");
   Pump.delete(downloadInfo);
```
### Get Task List
  
```
 //Get all the download tasks
List<? extends DownloadInfo> downloadInfoList = Pump.getAllDownloadList();
//Get the completed download task
List<? extends DownloadInfo> downloadInfoList = Pump.getDownloadedList();
//Get the downloading Task
List<? extends DownloadInfo> downloadInfoList = Pump.getDownloadingList();
//Get the download task filter by tag.
List<? extends DownloadInfo> downloadInfoList = Pump.getDownloadListByTag("tag");
```
All Tasks = completed Tasks + Downloading Tasks + Waiting Tasks。

### DownloadInfo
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


