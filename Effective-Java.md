<h1>2. 불필요한 객체 생성을 피하라</h1>
<p>불필요한 객체 생성이란, <strong>같은 작업을 반복하면서 매번 새로운 객체를 생성하는 것</strong>을 의미합니다. 이는 메모리 낭비 및 성능 저하를 일으킬 수 있으며, 가능하면 <strong>재사용 가능한 객체 구조</strong>로 개선해야 합니다.</p>


<h2>불필요한 객체 생성이란?</h2>
<pre><code class="language-java">public void process() {
    String s1 = new String("hello");  // 불필요
    String s2 = new String("hello");  // 또 생성
}
</code></pre>

<ul>
<li>
<p>위의 예시는 <code inline="">"hello"</code>라는 같은 내용을 가진 <code inline="">String</code> 객체를 매번 <code inline="">new</code>로 새로 생성합니다.</p>
</li>
<li>
<p>리터럴 <code inline="">"hello"</code>는 이미 상수 풀(String Constant Pool)에 있으므로 굳이 새로 만들 필요가 없습니다.</p>
</li>
</ul>

<h2>왜 피해야 하나?</h2>

항목 | 설명
-- | --
성능 저하 | 객체 생성을 반복하면 GC 부하가 증가하고, CPU/메모리 사용량이 커짐
메모리 낭비 | 불필요한 힙 메모리를 차지
유지보수 어려움 | 의미 없는 객체 생성은 코드 가독성을 떨어뜨림



<p><strong>Tip:</strong><br>
불변이고 상태 없는 객체는 재사용할 수 있는지 먼저 판단하고, 가능한 한 객체 생성을 줄이는 방향으로 리팩토링하는 습관을 가지야한다.<br>
이는 <strong>성능</strong>, <strong>가독성</strong>, <strong>유지보수성</strong> 모두를 높이는 좋은 개발 습관입니다.</p></body></html>