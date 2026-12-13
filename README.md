# SetFN Space · Windows x64

[한국어](#한국어) · [English](#english) · [日本語](#日本語) · [简体中文](#简体中文) · [Deutsch](#deutsch)

## 한국어

SetFN Space는 회사나 커뮤니티에서 운영하는 SpaceBuilder 서버에 접속하는 무료 Windows 클라이언트입니다. 동료가 채팅으로 보낸 파일을 열거나 모임 일정을 확인할 수 있습니다.

[최신 버전](https://github.com/setfn/setfn-space-desktop/releases/latest)에서 `setfn-space_{version}_windows_x64-setup.exe` 파일을 받아 실행하세요. 앱을 열고 관리자에게 받은 워크스페이스 주소를 추가한 뒤, 해당 워크스페이스 계정으로 로그인하세요.

파일 속성의 ‘디지털 서명’ 탭에서 서명자를 확인하세요. 파일을 받은 폴더에서 [PowerShell 명령](#sha-256)을 실행하면 SHA-256 값이 나옵니다. 같은 버전의 `SHA256SUMS`에서 파일 이름을 찾아 두 값을 비교하세요.

이 저장소에는 Windows 설치 파일과 서명, 체크섬을 올립니다. 소스 코드는 포함하지 않습니다.

[앱 소개](https://setfn.com/product/space) · [다운로드](https://setfn.com/download) · [모든 버전](https://github.com/setfn/setfn-space-desktop/releases)

## English

SetFN Space is a free Windows app that connects to the SpaceBuilder server your organization or community runs. You can open a file a colleague shared in chat or check when your group meets next.

Download `setfn-space_{version}_windows_x64-setup.exe` from the [latest release](https://github.com/setfn/setfn-space-desktop/releases/latest) page and run it. Open Space, add the workspace address your administrator gave you, and sign in with your workspace account.

To check the signer, open the file’s Properties and select Digital Signatures. In the folder where you saved the installer, [run this PowerShell command](#sha-256) and compare the file’s SHA-256 hash with its entry in `SHA256SUMS` from the same release.

This repository contains Windows installers, signatures and checksums. It does not include the source code.

[About Space](https://setfn.com/en/product/space) · [Downloads](https://setfn.com/en/download) · [All releases](https://github.com/setfn/setfn-space-desktop/releases)

## 日本語

SetFN Space は、社内やコミュニティで運用している SpaceBuilder サーバーに接続するための無料の Windows アプリです。チャットで受け取った資料を開いたり、次の集まりの予定を確認したりできます。

[最新版](https://github.com/setfn/setfn-space-desktop/releases/latest) から `setfn-space_{version}_windows_x64-setup.exe` をダウンロードして実行します。インストール後に Space を開き、管理者から案内されたワークスペースのアドレスを追加して、そのワークスペースのアカウントでログインしてください。

ファイルのプロパティで「デジタル署名」タブを開くと、署名者を確認できます。ダウンロード先のフォルダーで [PowerShell コマンド](#sha-256)で求めた SHA-256 の値を、同じリリースの `SHA256SUMS` と照合してください。

このリポジトリでは Windows 用のインストーラーと署名、チェックサムを配布しています。ソースコードは含まれていません。

[アプリの紹介](https://setfn.com/ja/product/space) · [ダウンロード](https://setfn.com/ja/download) · [すべてのリリース](https://github.com/setfn/setfn-space-desktop/releases)

## 简体中文

SetFN Space 是一款免费的 Windows 客户端，用于连接公司或社区自行管理的 SpaceBuilder 服务器。你可以打开同事在聊天中分享的文件，也可以查看下次活动的时间。

在[最新版本](https://github.com/setfn/setfn-space-desktop/releases/latest)页面下载并运行 `setfn-space_{version}_windows_x64-setup.exe`。安装后打开 Space，添加管理员提供的工作区地址，再用该工作区的账号登录。

打开文件属性，在“数字签名”选项卡中查看签名者。在下载目录中运行 [PowerShell 命令](#sha-256)，将得到的 SHA-256 值与同一版本的 `SHA256SUMS` 中对应的值进行比较。

本仓库提供 Windows 安装程序、签名和校验和，不包含源代码。

[应用介绍](https://setfn.com/zh-CN/product/space) · [下载](https://setfn.com/zh-CN/download) · [所有版本](https://github.com/setfn/setfn-space-desktop/releases)

## Deutsch

Mit der kostenlosen Windows-App SetFN Space verbinden Sie sich mit dem SpaceBuilder-Server Ihres Unternehmens oder Ihrer Community. Sie können zum Beispiel Dateien aus dem Teamchat öffnen oder den Termin für das nächste Treffen nachsehen.

Laden Sie die Datei `setfn-space_{version}_windows_x64-setup.exe` unter „[Aktuelle Version](https://github.com/setfn/setfn-space-desktop/releases/latest)“ herunter und führen Sie sie aus. Öffnen Sie Space und fügen Sie die Adresse Ihres Arbeitsbereichs hinzu. Sie erhalten die Adresse von Ihrem Administrator. Melden Sie sich dann mit Ihrem Konto an.

Den Herausgeber finden Sie in den Dateieigenschaften unter „Digitale Signaturen“. Öffnen Sie PowerShell im Downloadordner. Ermitteln Sie den SHA-256-Wert mit [diesem PowerShell-Befehl](#sha-256) und vergleichen Sie ihn mit dem Eintrag in `SHA256SUMS` derselben Version.

Dieses Repository enthält Windows-Installationsdateien, Signaturen und Prüfsummen. Der Quellcode ist hier nicht enthalten.

[Über die App](https://setfn.com/de/product/space) · [Downloads](https://setfn.com/de/download) · [Alle Versionen](https://github.com/setfn/setfn-space-desktop/releases)

## SHA-256

```powershell
Get-FileHash -Path .\setfn-space_*_windows_x64-setup.exe -Algorithm SHA256 | Format-List Path, Hash
```

[SetFN](https://setfn.com/)
