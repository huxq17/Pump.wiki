

### filter
 Filter the download information to be received, all received by default.

### onProgress
downloading.

### onSuccess
download success.

### onFailed
download failed.

### getDownloadInfo
Get download information.

### getStatus
Get download status.

### disable
Disable this observer and Pump will remove this observer later.

### enable
Enable this Observer.

### Example 
At Activity:
```
 DownloadObserver downloadObserver = new DownloadObserver() {
        @Override
        public void onProgress(int progress) {
            progressDialog.setProgress(progress);
        }

        @Override
        public boolean filter(DownloadInfo downloadInfo) {
            String url = downloadInfo.getUrl();
            return url.equals(url5);
        }

        @Override
        public void onSuccess() {
            progressDialog.dismiss();
            String apkPath = getDownloadInfo().getFilePath();
            APK.with(MainActivity.this)
                    .from(apkPath)
           //       .forceInstall();
                    .install();
            Toast.makeText(MainActivity.this, "Download Finished", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onFailed() {
            progressDialog.dismiss();
        }
    };
    @Override
    protected void onStart() {
        super.onStart();
        //Enable this Observer.
        downloadObserver.enable();
    }

    @Override
    protected void onStop() {
        super.onStop();
        //Disable this observer and Pump will remove this observer later.
        downloadObserver.disable();
    }
```