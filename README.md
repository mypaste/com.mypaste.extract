# 内容解析

MyPaste extension `com.mypaste.extract` (version `2.0.4`).

这个页面也列在 ⌘K 启动器里：输入 `>` 找到「解析」即可打开。

按内置规则与自定义模板识别手机号、邮箱、收货地址、身份证号、银行卡号、链接、IPv4、日期、金额与验证码，按分组高亮原文并列出可复制的值。设置窗口里粘贴一段文字即可解析，剪切坞的预览里也能对选中条目选用本扩展；卡片上的「提取关键信息」用同一套规则把识别到的值复制到剪贴板。模板可以自己增删，只保存在扩展私有目录；识别全部在扩展自己的进程里完成，不联网。在设置窗口里按 Cmd+D 把页面拆成独立窗口时，粘贴的原文和关掉的标签会一起过去，新窗口按同一份原文重新解析。

The same hand-written page serves two surfaces: the 解析 tab of the settings window, where the reader pastes text, and the dock's preview surface (`surface.role: "preview"`, forms `text` and `link`), where the page hides its paste half and reads the host's item text instead. Host 2026.1124.02 adds the panel shortcut 「扩展预览条目」 (⌘⇧E by default): one chord hands the selected card to this preview directly. Cmd+D detaches the settings page into a window of its own, carrying the pasted source and the chips the reader silenced; the new window scans that source again.

The page holds no matcher. Every rule lives in the package's own Go runtime: `extract.scan` returns the highlights, `extract.templates` reads and writes the reader's templates in the package's private storage, and the card action `extract.keyinfo` scans an entry with the stored templates and asks the host to copy a `名称：值` summary through the runtime's `copy` effect. The runtime validates what a shape alone cannot — the identity checksum and birth date, the Luhn check on cards, real calendar days and IPv4 octets — so an impossible value is not presented as a hit.

This repository is the extension's own source home, split out of the former `mypaste-code-extensions` monorepo. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and the marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Files

- `mypaste.plugin.json`: package identity and capability declaration.
- `panel.html`: one document for both surfaces — the settings menu page and the dock preview — drawing the grouped highlights and calling `extract.scan` / `extract.templates`.
- `src/`: the extension's own Go process — the ten built-in rules and the reader's templates, the value validation no shape alone can answer, and the `copy` effect behind the card action.

## Build

```bash
cd src && CGO_ENABLED=0 go build -trimpath ./cmd/mypaste-extract
```

The released archive carries the `extract` binary beside the manifest (darwin arm64) plus the page.

## 致谢

本扩展没有引入第三方代码，实现由本项目自己完成；解析规则由本项目自己维护。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
