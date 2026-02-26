原始下载事件参数由devtools-protocol/types/protocol.d.ts中的downloadWillBeginPayload定义，再进一步修改得自定义chromium内核。
退一步将获取下载页面的时间点提前到server侧首次触发下载事件时
CRBrowser._onDownloadWillBegin -> Browser._downloadCreated -> Download.constructor


