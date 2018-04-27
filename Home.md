Welcome to the myOkhttp wiki!<br>
![](https://github.com/a546530845/myOkhttp/blob/master/app/src/image/ok.png)<br>
1.HttpUtils用于普通请求
 /**
     * post请求  map是body
     *
     * @param url
     * @param map
     */
    public <T> void postMap(final Context mContext, final String url, Map<String, String> map, final Class<T> parser, final OnHttpTaskListener<T> mOnHttpTaskListener) {

        try {
            if (isOnline(mContext)) {
                FormBody.Builder builder = new FormBody.Builder();

                //遍历map,拼接
                if (map != null) {
                    for (Map.Entry<String, String> entry : map.entrySet()) {
                        if(null == entry.getValue()){
                        }else {
                            builder.add(entry.getKey(), entry.getValue().toString());
                        }
                    }
                }
                RequestBody body = builder.build();
                final Request request = new Request.Builder()
                        .url(url)
                        .post(body)
//                    .addHeader("accessToken", SharedPrefHelper.getInstance(mContext).getToken())//需要添加头部header,比如token的时候
                        .build();

                OnStart(mOnHttpTaskListener);
                client.newCall(request).enqueue(new Callback() {
                    @Override
                    public void onFailure(Call call, IOException e) {
                        OkHttpLogUtil.d(TAG + "HTTP请求失败：", e.toString());
                        OnError(mOnHttpTaskListener, e, mContext);
                        //如果在onError中提示失败的信息，则可以忽略下面的方法
                        CheckException(mContext, e);
                    }

                    @Override
                    public void onResponse(Call call, Response response) throws IOException {
                        if (response.isSuccessful()) {
                            try {
                                if (null == gson) {
                                    gson = new Gson();
                                }
                                OkHttpLogUtil.d(TAG, "JSON开始解析");
                                T result = gson.fromJson(response.body().string(), parser);
                                onSuccess(mOnHttpTaskListener, result);
                                OkHttpLogUtil.d(TAG, "JSON解析成功");
                            } catch (Exception e) {
                                OnError(mOnHttpTaskListener, e, mContext);
                                OkHttpLogUtil.d(TAG, "JSON解析出错" + e.toString());
                            }
                        } else {
                            HttpCodeException exception = new HttpCodeException(response.toString(), response.code());
                            OnError(mOnHttpTaskListener, exception, mContext);
                            CheckException(mContext, exception);
                            OkHttpLogUtil.d("返回成功错误=", response.toString());
                        }
                    }
                });
            } else {
                OnError(mOnHttpTaskListener, new Exception("HAS NO NETWORK"), mContext);
                Toast.makeText(mContext, showContentString, Toast.LENGTH_SHORT).show();
            }
        } catch (Exception e) {
            OkHttpLogUtil.d(TAG + ":http基类Exception=", e.toString());
        }

    }
2.UploadAndDownLoadHttpUtils
  /**
     * 上传文件
     *
     * @param actionUrl 接口地址
     * @param paramsMap 参数
     * @param callBack  回调
     * @param <T>
     */
    public <T> void upLoadFile(String actionUrl, HashMap<String, Object> paramsMap,  final Class<T> parser, final ReqProgressCallBack<T> callBack) {
        try {
            //补全请求地址
            MultipartBody.Builder builder = new MultipartBody.Builder();
            //设置类型
            builder.setType(MultipartBody.FORM);
            //追加参数
            for (String key : paramsMap.keySet()) {
                Object object = paramsMap.get(key);
                if(null != object){
                    if (!(object instanceof File)) {
                        builder.addFormDataPart(key, object.toString());
                    } else {
                        File file = (File) object;
                        MediaType Image = MediaType.parse("image/jpeg; charset=utf-8");
                        builder.addFormDataPart(key, file.getName(), createProgressRequestBody(Image, file, callBack));
                    }
                }

            }
            //创建RequestBody
            RequestBody body = builder.build();
            //创建Request
            final Request request = new Request.Builder().url(actionUrl).post(body).build();
            OnStart(callBack);
            client.newCall(request).enqueue(new Callback() {
                @Override
                public void onFailure(Call call, IOException e) {
                    Log.e(TAG, e.toString());
                    failedCallBack(upLoadFail, callBack, e);
                }

                @Override
                public void onResponse(Call call, Response response) throws IOException {
                    if (response.isSuccessful()) {
//                        String string = response.body().string();
//                        Log.e(TAG, "response ----->" + string);

                        if (null == gson) {
                            gson = new Gson();
                        }
                        T result = gson.fromJson(response.body().string(), parser);
                        successCallBack(result, callBack);
                    } else {
                        HttpCodeException exception = new HttpCodeException(response.toString(), response.code());
                        failedCallBack(upLoadFail, callBack, exception);
                    }
                }
            });
        } catch (Exception e) {
            Log.e(TAG, e.toString());
        }
    }

    /**
     * 创建带进度的RequestBody
     *
     * @param contentType MediaType
     * @param file        准备上传的文件
     * @param callBack    回调
     * @param <T>
     * @return
     */
    private <T> RequestBody createProgressRequestBody(final MediaType contentType, final File file, final ReqProgressCallBack<T> callBack) {
        return new RequestBody() {
            @Override
            public MediaType contentType() {
                return contentType;
            }

            @Override
            public long contentLength() {
                return file.length();
            }

            @Override
            public void writeTo(BufferedSink sink) throws IOException {
                Source source;
                try {
                    source = Okio.source(file);
                    Buffer buf = new Buffer();
                    long remaining = contentLength();
                    long current = 0;
                    for (long readCount; (readCount = source.read(buf, 2048)) != -1; ) {
                        sink.write(buf, readCount);
                        current += readCount;
                        Log.e(TAG, "current------>" + current);
                        progressCallBack(remaining, current, callBack);
                    }
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        };
    }


    /**
     * 下载文件
     *
     * @param fileUrl     文件url
     */
    public <T> void downLoadFile(String fileUrl,String appDir,HashMap<String, String> paramsMap, final ReqProgressCallBack<T> callBack) {
        final File file = new File(appDir);
        Log.e("运行","进入下载");
        if (file.exists()) {
//            successCallBack((T) file, callBack);
            successCallBack(downLoadSuccess, callBack);
            return;
        }
        OnStart(callBack);
        FormBody.Builder builder = new FormBody.Builder();

        //遍历map,拼接
        if (paramsMap != null) {
            for (Map.Entry<String, String> entry : paramsMap.entrySet()) {
                if(null == entry.getValue()){
                    Log.e("值为空","NULL");
                }else {
                    Log.e("值=",entry.getValue().toString());
                    builder.add(entry.getKey(), entry.getValue().toString());
                }

            }
        }
        Log.e("运行","进入下载1");
        RequestBody body = builder.build();
        final Request request = new Request.Builder()
                .url(fileUrl)
                .post(body)
//                    .addHeader("accessToken", SharedPrefHelper.getInstance(mContext).getToken())//需要添加头部header,比如token的时候
                .build();
        client.newCall(request).enqueue(new Callback() {
            @Override
            public void onFailure(Call call, IOException e) {
                Log.e(TAG, e.toString());
                failedCallBack(downLoadFail, callBack, e);
                Log.e("运行","进入下载2");
            }

            @Override
            public void onResponse(Call call, Response response) throws IOException {
                Log.e("运行","进入下载888");
                InputStream is = null;
                byte[] buf = new byte[2048];
                int len = 0;
                FileOutputStream fos = null;
                try {
                    long total = response.body().contentLength();
                    Log.e(TAG, "total------>" + total);
                    long current = 0;
                    is = response.body().byteStream();
                    fos = new FileOutputStream(file);
                    while ((len = is.read(buf)) != -1) {
                        current += len;
                        fos.write(buf, 0, len);
                        Log.e(TAG, "current------>" + current);
                        progressCallBack(total, current, callBack);
                    }
                    fos.flush();
                    Log.e("运行","进入下载3");
//                    successCallBack((T) file, callBack);
                    successCallBack(downLoadSuccess, callBack);
                } catch (IOException e) {
                    Log.e(TAG, e.toString());
                    Log.e("运行","进入下载4");
                    failedCallBack(downLoadFail, callBack, e);
                } finally {
                    try {
                        if (is != null) {
                            is.close();
                        }
                        if (fos != null) {
                            fos.close();
                        }
                    } catch (IOException e) {
                        Log.e(TAG, e.toString());
                        Log.e("运行","进入下载5");
                    }
                }
            }
        });
    }<br>
3.可以在AddCookiesInterceptor，ReceivedCookiesInterceptor中分别上传和获取cookies<br>
4.在LoggingInterceptor中打印网络日志<br>
5.经过测试，okhttp所有请求都很优秀，但是下载不够流畅，问题在于okhttp是在得到额response之后才将流转化为下载文件的，如果你不设置一个<br>
等待dialog的话体验很差，当然如果有转圈就不成问题，于是在下面在奉上一份原始下载文件的代码，供选择使用<br>
private void downLoadNewApp_xinye(String appName, String downLoadUrl,DownLoadAppRequestBean mDownLoadAppRequestBean) {
        InputStream is = null;
        FileOutputStream fos = null;
        boolean isSDCardExists = Environment.MEDIA_MOUNTED.equals(Environment.getExternalStorageState());
        // SD卡不存在就不去升级
        if (!isSDCardExists) {
            MyApplication.isAppUpgrading = false;// 下载终止
            mHandler_xingye.sendEmptyMessage(NO_SD_CARD);
            return;
        }
        try {
            MyApplication.isAppUpgrading = true;// 正在下载App
            cancelDownload = false;
            LogUtil.e("兴业开始下载", "xxxxxx");

            File directory = new File(getFileCacheDirectory());
            if (!directory.exists()) {
                directory.mkdirs();
            }
            String url_xinye = downLoadUrl+"fileId="+mDownLoadAppRequestBean.getFileId()+"&type="+mDownLoadAppRequestBean.getType();
            URL url = new URL(url_xinye);
            // 打开连接
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestProperty("Accept-Encoding", "identity");
            // 获得输入流
            is = connection.getInputStream();
            // 文件总大小
            double fileSize = connection.getContentLength();
            fos = new FileOutputStream(downloadAppFile_xinye);
            long notifUpdataPeriod = System.currentTimeMillis();
            byte[] buffer = new byte[1024];
            int len = 0;
            double hasDownLoadFileSize = 0;
            do {
                if ((len = is.read(buffer)) != -1) {
                    fos.write(buffer, 0, len);
                    hasDownLoadFileSize += len;
                    hadDownloadSize = (int) (hasDownLoadFileSize / fileSize * 100);
                    LogUtil.e("hadDownloadSize = ", hadDownloadSize + "");
                    LogUtil.e("fileSize = ", fileSize + "");
                    // 1s通知2次
                    if (System.currentTimeMillis() - notifUpdataPeriod > 500) {
                        // 发送消息更新进度条
                        notifUpdataPeriod = System.currentTimeMillis();

                        // 发送消息更新进度条
                        LogUtil.e("OkXinye=current,total=", hasDownLoadFileSize + "----" + fileSize + "");
                        hadDownloadSize = (int) (((double) hasDownLoadFileSize / fileSize) * 100);
                        mHandler_xingye.sendEmptyMessage(PROGRESS_UPDATE);

                    }
                } else {

                    *//*
                    * 下载完成
                            *//*
                            mHandler_xingye.sendEmptyMessage(PROGRESS_COMPLETE);
                    LogUtil.e("下载完成", "xxxxxx");

                    fos.flush();
                }
            } while (!cancelDownload);
        } catch (Exception e) {
            e.printStackTrace();
            LogUtil.e("兴业下载e=",e.toString());

            MyApplication.isAppUpgrading = false;
            ToastUtil.showShort(mContext, "下载失败");
            mHandler_xingye.sendEmptyMessage(PROGRESS_REMAIN_DIALOG);
        } finally {
            // 下载终止
            MyApplication.isAppUpgrading = false;
            try {
                if (is != null) {
                    is.close();
                }
                if (fos != null) {
                    fos.close();
                }
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }
