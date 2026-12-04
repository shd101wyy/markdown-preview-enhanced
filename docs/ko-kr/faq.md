# FAQ

1. **이 확장을 찾을 수 없습니까?**  
   확장의 전체 이름 `markdown-preview-enhanced` 를 검색하세요.

2. **html 파일을 내보냈고, 나만의 원격 서버에 배포하고 싶습니다. 그런데 수식 조판(MathJax 또는 KaTeX)이 동작하지 않습니다. 어떻게 해야 합니까?**  
   `HTML (offline)` 으로 내보내세요. 스크립트와 스타일이 파일 안에 들어갑니다. 그래도 MathJax는 CDN에서 불러오므로, 읽는 이가 온라인이어야 합니다. KaTeX는 수식에 필요한 모든 것이 파일 안에 있습니다.

3. **프레젠테이션 html 파일을 내보냈는데, GitHub Page에 넣거나 원격으로 배포하고 싶습니까?**  
   마지막 질문을 확인하세요.

4. **어두운 스타일 미리보기는 어떻게 얻습니까?**  
   미리보기를 우클릭한 다음 `Preview Theme` 에서 어두운 테마를 고르세요. 또는 `previewTheme` 설정을 바꾸세요.  
   `previewColorScheme` 설정은 VS Code나 시스템의 색상 테마에 따라 미리보기의 라이트 테마와 다크 테마 사이를 전환합니다.  
   `Markdown Preview Enhanced: Customize CSS (Global)` 명령을 실행한 다음 `style.less` 파일을 수정할 수도 있습니다. [사용자 정의 CSS](ko-kr/customize-css.md)를 참조하세요.

5. **미리보기가 엄청나게 느립니까?**  
   마크다운 파일이 너무 크거나, 수식 또는 그래프를 너무 많이 작성할 때 발생할 수 있습니다.  
   따라서 `Live Update` 기능을 비활성화하는 것이 좋습니다.  
   `Markdown Preview Enhanced: Toggle Live Update` 를 실행하여 비활성화할 수 있습니다. 또는 `liveUpdateDebounceMs` 설정을 올리세요.

6. **키보드 단축키가 작동하지 않습니까?**  
   `Preferences: Open Keyboard Shortcuts` 를 실행하고 그 명령어를 검색하여, 다른 명령어가 같은 키를 가져가고 있는지 확인하세요. 원인을 찾을 수 없으면 GitHub에 이슈를 올리세요.

7. **Code Chunk가 실행되지 않습니까?**  
   Code Chunk는 `enableScriptExecution` 설정이 켜져 있을 때만 실행됩니다. [Code Chunk](ko-kr/code-chunk.md)를 참조하세요.

8. **PlantUML 다이어그램이 그려지지 않습니까?**  
   확장에는 `plantuml.jar` 가 포함되어 있지 않습니다. `plantumlJarPath` 또는 `plantumlServer` 를 설정하세요. [다이어그램](ko-kr/diagrams.md)을 참조하세요.

9. **웹용 VS Code에서 내보내기가 제공되지 않습니까?**  
   웹 확장은 프로그램을 실행할 수 없으므로, 거기에는 내보내기가 없습니다. [VS Code에 설치](ko-kr/vscode-installation.md)를 참조하세요.
