# SAG Web Clipper

一个基于 Defuddle 的独立网页转 Markdown 扩展。保存功能无需 SAG Wiki 或 Obsidian 即可使用；SAG Wiki 仅提供安装包下载，以及对保存文件夹的可选索引。

## 构建

```sh
npm run build:clipper
# macOS 且安装了完整 Xcode 时：
npm run build:clipper:safari
```

桌面端构建在所有平台都会包含 Chrome/Edge 的 ZIP 包。在 macOS 上，需要通过 `src-tauri/clipper/sag-web-clipper-safari.dmg` 或环境变量 `SAG_CLIPPER_SAFARI_DMG` 提供一个已公证的 Safari DMG。若没有安装包，普通构建会禁用 Safari 导出。对于必须包含该安装包的构建，设置 `SAG_REQUIRE_SAFARI_CLIPPER=1`。桌面端构建会验证并保留提供的安装包，不会用未签名的测试构建替换它。解压后的扩展输出到 `browser-extension/build/`。

Chrome/Edge 包使用"加载已解压的扩展程序"方式安装。Safari 源码构建采用本地 ad-hoc 签名，需要开启"允许未签名扩展"。测试构建使用独立的 `com.sag.webclipper.development` 标识符和 `safari-development-derived` 目录，因此不会抢占已安装正式版的注册信息；其 DMG 保留在 `browser-extension/build/` 中。要准备使用正式标识符的发布版应用，运行 `node browser-extension/build.mjs --safari --release`。Xcode 仍以开发标识符构建，等待签名的正式副本会写入 `browser-extension/build/safari-release.noindex/SAG Web Clipper.app`。不要启动未签名的正式副本。

可分发的 Safari 应用必须先使用 Developer ID 证书签名、通过 Apple 公证，并在打包前完成 stapler 装订。用 `node browser-extension/package-safari-dmg.mjs "<app-path>" "<output.dmg>"` 创建 DMG，然后同样对 DMG 进行签名、公证和装订。保存的 Finder 布局会显示应用和一个指向"应用程序"的快捷方式；该打包器只使用 macOS 工具，不会更改 Safari 设置。浏览器商店的发布是独立的流程。

将构建好的 Safari 应用复制到发布目录，然后用 `node browser-extension/sign-safari.mjs sign "<app-path>" "<Developer ID identity>"` 签名。此操作会保留每个 Xcode target 的有效 entitlements，并移除调试器访问权限。安装助手应用需要 `com.apple.security.network.client` 才能启动 WebKit；如果只用文件保存相关的 entitlements 对两个 target 重新签名，会移除该设置，导致安装助手窗口空白。用 `node browser-extension/sign-safari.mjs verify "<app-path>"`、`xcrun stapler validate` 和 `spctl --assess --type execute` 验证最终应用。挂载最终 DMG，把应用复制到"应用程序"，并启动安装后的副本，检查语言选择器和扩展状态是否显示：启用状态下点击"完成"（Done）应关闭安装助手，禁用状态下应提供 Safari 设置入口。

## 保存行为

- 右键菜单会在浏览器窗口中央打开一个 520 × 660 的预览窗口，内含原始网页内容。没有工具栏剪藏按钮，也没有相关设置开关。安装和更新不会自定义 Safari 的地址栏或工具栏布局；使用时只需网页右键菜单即可。浏览器自身仍可能显示其扩展管理入口，Safari 用户可以从工具栏移除它，Chrome/Edge 用户可以取消固定。右键菜单不使用浏览器操作弹窗。窗口显示标题、来源 URL、Markdown 内容和目标位置。点击"保存"前不会写入任何文件；点击"取消"或关闭窗口会丢弃预览内容。即使来源标签页发生变化或关闭，保存仍使用预览时的内容。
- Chrome/Edge：需要 `downloads` 权限，保存到浏览器默认下载目录，可选择"另存为"对话框。
- Safari：需要 `nativeMessaging` 权限，原生处理程序随扩展自身的应用一起提供。其沙箱允许写入用户授权的文件夹和系统"下载"目录，不涉及任何 SAG Wiki 连接。
- 默认保存位置为 `Documents/sag-wiki/clippings`。Safari 直接写入这个固定目录，不使用书签或文件夹选择器，依靠限定在 `/Documents/sag-wiki/` 的沙箱例外实现；它解析的是真实用户主目录，而非应用容器。macOS 仍可能弹出自身的"文稿"访问权限提示。Chrome/Edge 在首次保存时确认默认文件夹。自定义目标位置使用浏览器目录句柄或 Safari 安全作用域书签。设置项的更改在点击"保存设置"之前都只是草稿；只有在应用目标位置更改之后才会出现索引提示。可选的"下载"模式使用相对子目录 `clippings`。
- 新文件包含来源 URL、标题和抓取时间。原始文件不会被覆盖；图片保留其来源 URL。
- SAG Wiki 的索引是可选的：在 SAG Wiki 的文件夹管理器中把实际保存文件夹添加一次即可。扩展本身不会打开本地 HTTP 连接，也不使用连接码。

Windows 桌面安装包包含 Chrome/Edge 的 ZIP 包。默认文件夹通过 `dirs::document_dir` 使用系统"文稿"位置；选定的保存位置是浏览器目录句柄，而非字符串路径。文件名和包配置检查位于 `tests/web-clipper-windows.test.js`，但这些检查不能替代 Windows 运行时验证。

## 界面

弹窗、设置页、右键菜单和常见保存错误提示均支持简体中文和英文。语言跟随浏览器设置，或采用设置页中的显式选择。Safari 安装助手应用有独立的语言选择器。系统对话框遵循操作系统语言。浅色和深色主题都使用黑、白、灰配色。设置页文字和控件为 18px，标题为 26px。16、32、48 和 128px 的扩展 PNG 图标由 `assets/toolbar-icon.svg` 渲染生成；Safari 应用包含完整的 AppIcon 资源集。所有扩展图标和打包后的 macOS 应用图标均使用透明背景，包括 Safari 右键菜单图标。

## 验证

```sh
npm run test -- tests/web-clipper.test.js tests/web-clipper-preview.test.js tests/web-clipper-localization.test.js tests/web-clipper-windows.test.js tests/web-clipper-destinations.test.js tests/web-clipper-settings.test.ts
swiftc browser-extension/safari/ClipFileStore.swift browser-extension/tests/ClipFileStoreTests.swift -o /tmp/sag-clipper-file-tests
/tmp/sag-clipper-file-tests
```

## 许可

[Defuddle](https://github.com/kepano/defuddle) 采用 MIT 许可。其许可证随每个包一同提供，并保留捆绑依赖的声明。未使用 Obsidian 的品牌、标识或宣传素材。
