여름 AI STUDIO / Open Generative AI Mobile v0.3.2

기존 모바일 스튜디오와 기존 작업실 기능을 유지하면서 대본 스튜디오를 실제 Gemini AI 생성 방식으로 개선했습니다.

대본 스튜디오
- 자동 제작 / 직접 설정 전환
- 장르 자동 추천 및 다양한 장르 선택
- 30초~20분 길이 선택, 화면 비율 및 연출 톤 설정
- 등장인물·결말·장면 수 직접 지정
- Gemini 3.6 Flash 기반 실제 대본 생성
- 인물 설정, 줄거리, 장면별 화면·행동·감정·대사·연출을 포함한 완성 대본 요청
- 대본 편집, 복사, TXT 저장, 기기 내 보관함, 영상 스튜디오 전달

사용 방법
1. GitHub Pages 사이트의 대본 스튜디오를 엽니다.
2. Google AI Studio에서 Gemini API 키를 발급합니다: https://aistudio.google.com/app/apikey
3. 대본 스튜디오 API 키 칸에 키를 붙여 넣고 주제와 조건을 설정합니다.
4. AI 완성 대본 생성 버튼을 누릅니다. 생성 후 API 키 입력칸은 자동으로 비워집니다.

중요한 보안·요금 안내
- API 키는 HTML 파일이나 GitHub 저장소에 포함하지 않습니다. 브라우저 입력칸에서만 사용하고 요청 후 입력칸을 비웁니다.
- 이 방식은 개인 테스트용 브라우저 직접 호출입니다. 공개 서비스에서는 서버 측 프록시와 키 보호가 필요합니다.
- Gemini 무료 등급의 제공 여부·사용량 한도는 Google 계정, 모델, 지역 및 정책에 따라 달라질 수 있습니다. 무료 한도를 넘으면 유료 과금이 발생할 수 있으므로 AI Studio에서 한도와 결제 설정을 확인하세요.
- 무료 등급 데이터 처리 정책이 적용될 수 있으니 개인정보, 비밀, 민감한 자료를 입력하지 마세요. 요청에는 store=false를 사용합니다.
- 이미지·영상 생성 엔진은 별도 연결이 필요합니다. 기존 이미지/영상/음성/립싱크 화면과 작업실 기능은 유지됩니다.
\n v0.3.2: 장면별 이미지 프롬프트 출력, 인물·연도 연속성 강화, 중복 본문 방지.\n

v0.3.5: 선택적으로 Gemini API 키를 이 브라우저의 localStorage에 저장하고 자동 불러오기/삭제 기능을 추가했습니다. 저장은 기본 해제이며, 공용 기기에서는 저장하지 마세요. 브라우저 데이터 삭제 시 저장된 키도 사라집니다.


v0.3.5: Restored actual image generation button using the existing Cloudflare Worker endpoint and Flux 1 Schnell. Generated images can be previewed, downloaded, and saved to the local workroom.
