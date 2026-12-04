# AI 번역

Markdown Preview Enhanced는 노트의 미리보기를, 여러분이 고른 AI 제공자가 중국어로 번역한 것으로 표시할 수 있다. 번역은 미리보기에서 원본 텍스트를 대신하며, 파일 자체는 바뀌지 않는다.

## 설정하기

1. `aiTranslationProvider` 와 `aiTranslationModel` 설정을 정한다. 예를 들어 `openai` 와 `gpt-4o-mini`. 제공자는 [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai) 의 제공자 목록의 id이다. 예: `openai`, `anthropic`, `deepseek`, `minimax-cn`, `google`, `groq`, `mistral`, `openrouter`, `xai` 또는 `zai`.
2. `Markdown Preview Enhanced: Set AI Translation API Key` 를 실행하고 그 제공자의 키를 입력한다. 키는 파일이 아니라 VS Code의 보안 저장소(secret storage)에 보관된다.

노트를 번역하기 전에는 아무 것도 제공자에게 보내지지 않는다.

## 노트 번역하기

노트의 미리보기를 열고 `Markdown Preview Enhanced: Translate Current Preview` 를 실행하거나, 미리보기를 우클릭해 `Translate` 를 고른다.

- 노트의 첫 번역은 문서 전체를 하나의 요청으로 보낸다. 미리보기는 번역이 도착하는 동안에도 그것을 표시한다.
- 그 뒤의 번역은 지난 번 이후 바뀐 블록만 보낸다. 번역된 블록은 그것을 번역한 제공자와 모델별로, [전역 설정 폴더](ko-kr/config.md)의 `ai-translation-cache/blocks` 폴더에 캐시된다.
- 미리보기의 목차는 번역된 문서의 목차이다. [내보내기](ko-kr/html.md)는 디스크의 원본 파일을 쓰므로, 번역은 내보내지지 않는다.
- 요청은 출력 채널 `MPE AI Translation` 에 기록된다.

`aiTranslationAutoUpdate` 설정이 켜져 있으면, 미리보기가 번역을 표시하고 있는 동안 입력을 멈춘 뒤 3초 후에 바뀐 블록이 다시 번역된다. 기본값은 꺼져 있다. 여러분의 동작 없이는 요청이 이루어지지 않도록 하기 위해서다.

## 원본 보기

`Markdown Preview Enhanced: Show Original Translation` 을 실행하거나, 미리보기를 우클릭해 `Show Original` 을 고른다. 미리보기를 새로 고치는 버튼도 번역을 끝낸다.

> 번역의 언어는 중국어이며 바꿀 수 없다.
>
> 메뉴의 `Translate` 항목은 웹용 VS Code에는 나타나지 않는다.

[➔ 설정](ko-kr/settings.md)
