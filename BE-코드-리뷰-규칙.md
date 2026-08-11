<h2>1. 기본 원칙</h2>
<ul>
<li>모든 변경 사항은 Pull Request를 통해 반영합니다.</li>
<li>PR 작성자는 자신의 PR을 직접 승인하지 않습니다.</li>
<li>상대 팀원에게 최소 1회의 리뷰를 받습니다.</li>
<li>리뷰 요청 전에 작성자가 먼저 변경 사항을 점검합니다.</li>
<li>합의가 필요한 내용은 PR 안에서 결정하고 필요한 경우 관련 문서에 반영합니다.</li>
<li>피드백시 근거를 첨부하는 것을 지향합니다. (블로그, 공식문서 등)</li>
<li>잘한 점도 함께 피드백합니다. (긍정적 리뷰 포함)</li>
</ul>
<h2>2. 전체 진행 과정</h2>
<pre><code>Issue 생성
→ 작업 브랜치 생성
→ 기능 구현 및 테스트
→ PR 생성
→ 리뷰 요청
→ 피드백 반영
→ 재검토 요청
→ Approve
→ Merge
</code></pre>
<h2>3. 리뷰 기한</h2>
<ul>
<li>리뷰는 PR을 생성한 다음 날 <code>23:59</code>까지 완료합니다.</li>
<li>기한 내 리뷰가 어렵다면 마감 전에 상대 팀원에게 알리고 새로운 리뷰 일정을 합의합니다.</li>
<li>피드백 반영 후 재검토가 필요하면 <code>Re-request review</code>를 요청합니다.</li>
<li>긴급한 PR은 리뷰 요청 후 메신저로 직접 알립니다.</li>
</ul>
<h2>4. 리뷰 방식</h2>
<p>코멘트 앞에 <code>r:</code>, <code>c:</code>, <code>a:</code> 접두어를 붙여 중요도와 성격을 표시합니다.</p>

Prefix | 의미 | 처리 방법
-- | -- | --
r: | Request Changes | 문제, 보안 위험 또는 컨벤션 위반 등 Merge 전에 반드시 해결해야 하는 의견
c: | Comment | 반영을 권장하지만 작성자의 판단과 논의를 거쳐 결정할 수 있는 의견
a: | Acceptable | 개인적인 선호나 사소한 제안으로, 반영하지 않아도 Merge할 수 있는 의견


<p><strong>작성 예시</strong></p>
<pre><code>r: 인증 토큰이 로그에 포함될 수 있습니다.
민감 정보가 기록되지 않도록 제거해야 합니다.
</code></pre>
<pre><code>c: 이 검증 로직을 도메인으로 이동하면
Service의 책임을 줄일 수 있을 것 같습니다.
</code></pre>
<pre><code>a: 개인적으로는 builder 방식이 더 읽기 좋지만,
현재 구현을 유지해도 괜찮습니다.
</code></pre>
<h2>5. Merge 규칙</h2>
<p>다음 조건을 모두 만족해야 Merge할 수 있습니다.</p>
<ul>
<li>CI와 전체 테스트가 통과했습니다.</li>
<li>팀원의 Approve를 받았습니다.</li>
<li>Merge conflict가 없습니다.</li>
</ul>
<p>마지막으로 Approve한 리뷰어가 직접 Merge합니다.</p>
<!-- notionvc: c78088b1-f3ee-4be3-8992-1fe1a06cf0a0 -->