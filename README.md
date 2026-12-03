# PDF 편집기

브라우저에서만 동작하는 PDF 편집기입니다. 파일은 서버로 전송되지 않고, 모든 처리가 사용자의 브라우저 안에서 이뤄집니다.

## 기능
- 페이지 정리: 합치기, 나누기(범위·쪽수·한 쪽씩, ZIP), 삭제, 회전, 끌어서 순서 바꾸기
- 넣기: 텍스트(글꼴·크기·굵게·색), 메모, 형광펜, 흰색 덮기, 이미지, 서명, 도장
- 글꼴: 기본 한글 글꼴 5종 + PC 설치 글꼴(Chrome·Edge) 또는 글꼴 파일(.ttf .otf .ttc). 글꼴에 없는 글자는 프리텐다드로 대체
- 양식 채우기, 워터마크, 암호(AES-256)
- 글자 인식(OCR, 한국어·영어)으로 검색 가능한 PDF 만들기

## 실행
빌드 과정이 없는 정적 사이트입니다.

- 로컬: `python -m http.server 8765` 후 http://localhost:8765
- 배포: Vercel에서 이 저장소를 Import (Framework Preset: Other, Build Command 없음)

`index.html`을 파일로 직접 열면(file://) 브라우저 보안 때문에 동작하지 않습니다.

## 사용한 오픈소스
pdf.js, pdf-lib(@cantoo/pdf-lib), fontkit(@cantoo/fontkit), JSZip, Tesseract.js,
Pretendard, 나눔고딕·나눔명조·나눔손글씨 펜, 도현체 (모두 OFL)
