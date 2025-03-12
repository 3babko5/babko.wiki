<html>
<body>
<h2><strong>커밋 메시지 기본 구조</strong></h2>
<pre><code class="language-bash">&lt;type&gt;: &lt;description&gt;

[optional body]
<br>
[optional footer(s)]
</code></pre>
<pre><code class="language-bash">&lt;타입&gt;: &lt;설명&gt;

[본문 (선택 사항)]

[꼬리말 (선택 사항)]
</code></pre>
<p><strong>예시</strong></p>
<pre><code class="language-bash">feat: 회원가입 기능 추가

- 회원가입 API 개발
- 이메일 중복 확인 추가
</code></pre>


<h2><strong>커밋 메시지 컨벤션</strong></h2>
<h3><strong>커밋 유형 지정 (영어 대문자로 작성)</strong></h3>

<br>

커밋 유형 | 설명
-- | --
feat | 새로운 기능 추가
init | 프로젝트 초기 설정, 신규 파일 생성
fix | 버그 수정
docs | 문서 수정
refactor | 코드 리팩토링 (기능 변경 없음)
update | 기능 수정 (정책 변경 등)
test | 테스트 코드 추가
move | 파일 이동 및 정리
build | 빌드 관련 변경, 의존성 추가/삭제
comment | 주석 추가 및 변경
del | 기능/파일 삭제

<br><br>


<h3><strong>커밋 메시지 작성 규칙</strong></h3>
<p><strong>제목과 본문을 빈 줄로 분리</strong></p>
<pre><code class="language-bash">feat: 회원가입 기능 추가

- 회원가입 API 개발
- 이메일 중복 확인 추가
</code></pre>
<p><strong>제목은 소문자로 작성, 끝에는 <code inline="">.</code> 금지</strong><br>
❌ <code inline="">Feat: 회원가입 기능 추가.</code> (X)<br>
✅ <code inline="">feat: 회원가입 기능 추가</code> (O)</p>
<p><strong>제목은 50자 이내</strong><br>
❌ <code inline="">feat: 회원가입 API 개발을 진행하면서 이메일 중복 확인 기능까지 추가 및 기타 수정 사항 반영</code> (X)<br>
✅ <code inline="">feat: 회원가입 API 개발 및 이메일 중복 확인 추가</code> (O)</p>
<p><strong>본문에는 변경 사항과 이유 설명 (어떻게보다는 "무엇 &amp; 왜"를 설명)</strong></p>
<pre><code class="language-bash">fix: 회원가입 오류 수정

- 비밀번호 검증 로직 수정
- 유효성 검사 강화
</code></pre>
<p><strong>여러 개 항목이 있을 경우 리스트(<code inline="">-</code>) 사용</strong></p>
<pre><code class="language-bash">refactor: 회원가입 서비스 리팩토링

- 서비스 로직 분리
- 예외 처리 추가
- 기존 코드 리팩토링
</code></pre>
<p><strong>타입 뒤에는 반드시 <code inline="">:</code> (콜론+공백) 필요</strong>
❌ <code inline="">feat 회원가입 기능 추가</code> (X)<br>
✅ <code inline="">feat: 회원가입 기능 추가</code> (O)</p>


<br>

<h2><strong>좋은 커밋 메시지를 작성해야 하는 이유</strong></h2>
<ul>
<li><strong>팀원과의 원활한 소통</strong></li>
<li><strong>편리하게 과거 기록 추적 가능</strong></li>
<li><strong>실무에서 익숙해지기 위해 필수</strong></li>
</ul>

<br>

<p><strong>한 커밋에는 한 가지 문제만 해결할 것!</strong></p>
<ul>
<li>여러 개의 문제를 한 커밋에 담으면 추적하기 어려움.</li>
<li>작은 단위로 커밋하면 나중에 되돌리기 쉬움.</li>
</ul>


<br>

<h2><strong>CLI에서 여러 줄 커밋 메시지 작성하는 방법</strong></h2>
<p><strong>쌍따옴표(<code inline="">"</code>)를 닫지 않고 개행 후 마지막에 닫기</strong></p>
<pre><code class="language-bash">git commit -m "feat: 회원가입 기능 추가

- 회원가입 API 개발
- 이메일 중복 확인 추가"
</code></pre>


<br><br>

<h2><strong>꼬리말 (Footer) 사용하기</strong></h2>
<ul>
<li><strong>관련 이슈 번호나 브레이킹 체인지 등을 설명할 때 사용</strong></li>
</ul>
<pre><code class="language-bash">BREAKING CHANGE: 모든 인증 요청에 JWT 토큰이 필요합니다.
이전 버전의 세션 기반 인증은 더 이상 동작하지 않습니다.

Resolved: #123
</code></pre>


<br><br>

<h2><strong>커밋 메시지 템플릿 적용하기</strong></h2>
<h3><strong><code inline="">.gitmessage.txt</code> 생성</strong></h3>
<pre><code class="language-bash"># &lt;타입&gt;: &lt;변경 요약&gt;

<br>
/*
예: feat: 기존 인증 방식 제거

<본문 - 상세 설명>
무엇을 변경했는지 설명합니다.
예: 다크 모드를 활성화할 수 있는 토글 버튼을 추가했습니다.

변경한 이유나 배경을 설명합니다.
예: 사용자가 저조도 환경에서도 편리하게 사용할 수 있도록
    다크 모드 기능을 추가하였습니다.
- UI 설정에서 라이트와 다크 테마를 전환할 수 있습니다.
- 다크 테마는 기본적으로 환경 설정에 맞춰 자동 전환됩니다.

<푸터 - 관련 정보>
예: Resolved #123

------------- 참고 -------------  
| 타입      | 설명 |
|----------|------------------------------|
| ✨ feat  | 새로운 기능 추가 |
| 🎉 init  | 프로젝트 초기 설정, 신규 파일 생성 |
| 🩹 fix   | 버그 수정 |
| 📝 docs  | 문서 수정 |
| ♻️ refactor | 기능 변경 없이 코드 개선 |
| 🔧 update | 정책 변경 등 기능 수정 |
| 💻 build | 빌드 관련 변경, 의존성 추가/삭제 |
| 🌱 comment | 주석 추가 및 변경 |
| 🚚 move  | 파일 이동 및 정리 |
| 🔥 del   | 기능/파일 삭제 |
| 🍻 test  | 테스트 코드 추가 |

<변경 요약(제목)>
- 커밋 타입 뒤에는 반드시 `:` (콜론+공백)을 추가합니다.
- 변경 사항을 50자 이내로 간결하게 작성합니다.
- 문장 끝에 마침표(.)를 사용하지 않습니다.
예: `feat: 다크 모드 추가` / `fix(auth): 로그인 오류 수정`

<본문>
- 제목과 본문 사이에 빈 줄을 추가합니다.
- 무엇을, 왜 변경했는지 설명합니다.
- 각 줄은 72자 이내로 유지하며, 세부 사항은 "-" 기호로 구분합니다.

<푸터>
- 본문과 푸터 사이에 한 줄을 띄웁니다.
- 관련 이슈 번호를 명시합니다. (예: Resolved #123)
- 브레이킹 체인지가 있을 경우 명시합니다.
*/


<br>

</code></pre>

<br><br>


<h3><strong>Git 설정에서 템플릿 적용</strong></h3>
<pre><code class="language-bash">git config --global commit.template ~/.gitmessage.txt
</code></pre>
<ul>
<li><strong>전역 적용 (<code inline="">--global</code>) → 모든 프로젝트에서 사용</strong></li>
<li>특정 프로젝트에만 적용하려면 <code inline="">--global</code> 생략 후 프로젝트 디렉토리에서 실행</li>
</ul>


<br><br>

<h3><strong>커밋 메시지 작성 시 자동 적용</strong></h3>
<pre><code class="language-bash">git commit
</code></pre>
<ul>
<li><code inline="">git commit</code> 실행 시 템플릿이 자동으로 표시됨</li>
</ul>


</body>
</html>