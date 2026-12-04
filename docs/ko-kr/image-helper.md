# Image Helper

Image Helper는 이미지를 빠르게 복사하고 업로드할 수 있도록 도와준다.

## 사용 방법

Image Helper를 열려면 `Markdown Preview Enhanced: Image Helper` 명령을 실행하거나 미리보기에서 마우스 우클릭하여 `Image Helper` 옵션을 선택한다. 헬퍼는 미리보기 안에서 열리므로, Markdown 파일이 열려 있고 그 미리보기가 표시되어 있어야 한다.

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**: 이미지의 주소를 입력하고 <kbd>enter</kbd> 를 누른다. 이미지로의 링크가 편집기에 삽입된다.
- **Copy image to … folder**: 상자에 이미지 파일을 놓거나, 클릭하여 파일을 고른다. 각 파일은 `imageFolderPath` 설정의 폴더 — 기본값은 워크스페이스 루트의 `assets` — 로 복사되고, 그것으로의 링크가 삽입된다.
- **Upload**: 상자에 이미지 파일을 놓거나, 클릭하여 파일을 고른다. 각 파일이 업로드되고, 그것으로의 링크가 삽입된다. 드롭다운 상자가 서비스를 고른다. 이것은 `imageUploader` 설정이다: `imgur`, `sm.ms` 또는 `qiniu`. Qiniu는 `qiniuAccessKey`, `qiniuSecretKey`, `qiniuBucket`, `qiniuDomain` 설정이 필요하다.

`Markdown Preview Enhanced: Show Uploaded Images` 명령은 [전역 설정 폴더](ko-kr/config.md)의 `image_history.md` 파일을 연다.

> 편집기에 이미지를 붙여넣거나, 편집기 위로 이미지 파일을 드래그해 놓는 것은 VS Code에서 지원되지 않는다. 그럴 때는 Image Helper를 사용한다.

설정은 [설정](ko-kr/settings.md)에 설명되어 있다.

[➔ AI 번역](ko-kr/ai-translation.md)
