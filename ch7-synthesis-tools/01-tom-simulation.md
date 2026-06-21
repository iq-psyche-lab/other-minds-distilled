# 🧠 ToM 과제 시뮬레이션

*틀린 믿음 추론을 알고리즘으로 구현하면, 마음이론(Theory of Mind)은 마법적 직접 접근이 아니라 **관찰 이력 → 믿음 → 행동 예측**이라는 명시적 계산임이 드러난다.*

## 🎯 핵심 질문

4–5세 아동이 갑자기 통과하기 시작하는 틀린 믿음 과제(false-belief task)는 흔히 "마음을 읽는 능력이 켜졌다"는 식으로 신비화된다. 그러나 "마음을 읽는다"는 표현은 설명이 아니라 설명되어야 할 것에 붙인 이름이다. 우리가 정말로 물어야 할 것은 이것이다: 타인의 틀린 믿음을 귀인하는 일을 **단계별 계산으로 분해**하면 무엇이 남는가? 그 계산은 어떤 상태를 추적하고, 어떤 입력에서 어떤 출력을 산출하며, 어디서 실제 세계 상태와 갈라지는가?

이 문서의 논지는 다음과 같다. **틀린 믿음 추론은 (i) 각 에이전트의 관찰 이력을 분리 추적하고, (ii) 믿음을 "그 에이전트가 마지막으로 관찰한 세계 상태"로 갱신하며, (iii) 행동을 "실제 위치가 아니라 믿는 위치"에서 예측하는, 완전히 명시적인 상태 추적 알고리즘으로 구현된다. 1차 믿음은 세계에 대한 믿음, 2차 믿음은 "타인의 믿음에 대한 믿음"이며, 후자는 동일한 알고리즘의 재귀적 중첩이다. 이를 코드로 돌려 보면 ToM은 마법이 아니라 자기와 세계를 분리해 표상하는 부기(bookkeeping)임이 드러난다 — 그러나 이 부기가 "Sally가 정말로 무언가를 믿는 것이 어떤 것인지"를 설명하는 것은 아니다.**

## 🌍 어디서 마주치나

- 숨바꼭질을 하는 아이가 "엄마는 내가 여기 있는 줄 모른다"를 계산해 일부러 같은 자리에 숨을 때 — 타인의 믿음과 실제를 분리하는 부기의 일상판.
- 서프라이즈 파티를 기획하며 "주인공은 우리가 집에 없다고 믿어야 한다"를 관리할 때 — 타인의 믿음 상태를 의도적으로 조작하는 2차 추론.
- 거짓말과 기만 — 기만은 "상대의 믿음을 실제와 다르게 만든다"는 정확히 ToM의 부기를 악용한다.
- 협상에서 "상대는 내가 X를 원한다고 생각한다, 그러나 사실 나는 Y를 원한다"를 추적할 때 — 2차·3차 믿음의 실전.

→ 형제 문서: 이 알고리즘이 형식화하는 발달·신경 현상의 원전은 [Ch2-02 틀린 믿음 귀인](../ch2-theory-of-mind/02-false-belief.md)과 [Ch2-06 ToM의 고급 단계](../ch2-theory-of-mind/06-higher-order-tom.md)에서 다룬다. 이 문서는 그 개념을 **실행 가능한 코드**로 옮긴다.

## 🔍 직관의 함정

**오해 1 — "틀린 믿음을 추론하려면 특별한 '마음 읽기' 모듈이 필요하다."**
반박: 필요한 것은 특별한 모듈이 아니라 **두 종류의 상태를 분리해 들고 있는 능력**이다. 하나는 세계의 실제 상태, 다른 하나는 "각 에이전트가 마지막으로 본 상태". 후자를 전자로 자동 덮어쓰지 않는 것 — 그것이 전부다. 3세 아동의 실패는 "모듈 부재"가 아니라 "자기 지식으로 타인의 믿음을 덮어쓰는" 표상 분리의 미성숙으로 더 잘 설명된다.

**오해 2 — "ToM 알고리즘은 타인이 실제로 믿는 것을 알아낸다."**
반박: 알고리즘이 산출하는 것은 타인의 믿음에 대한 *관찰자의 모형*이지 타인의 믿음 자체가 아니다. 모형은 관찰 이력이 불완전하면 틀린다(2차 오귀인). 코드는 "Sally는 바구니를 믿는다"고 출력하지만, 이것은 관찰자가 Sally의 관찰 이력을 추적한 결과일 뿐, Sally의 머릿속에 직접 접근한 것이 아니다.

**오해 3 — "2차 믿음은 1차 믿음과 질적으로 다른 능력이다."**
반박: 2차 믿음은 동일한 "믿음 = 마지막 관찰" 규칙을 한 단계 중첩한 것이다 — $B_A(B_B(s))$는 "A가 추적하는 'B의 관찰 이력'"이다. 질적 차이가 아니라 **재귀 깊이의 차이**이며, 깊이마다 작업기억 부하가 지수적으로 증가하는 것이 통과 연령이 늦어지는(6–7세) 이유다.

## ⚙️ 알고리즘 분석

### 분석 1 — 믿음 = 마지막으로 관찰한 세계 상태

**전제.** 에이전트 $a$는 세계 상태 $s \in S$를 직접 관찰할 때만 그에 대한 믿음을 갱신한다. 관찰하지 못한 변화는 믿음에 반영되지 않는다.

**절차.** 믿음 함수 $B_a$를 시점 $t$의 함수로 정의한다.

$$
B_a^{(t)}(s) =
\begin{cases}
s_{\text{world}}^{(t)} & a \text{ 가 } t \text{ 에 관찰함} \\[4pt]
B_a^{(t-1)}(s) & \text{그 외 (믿음 유지)}
\end{cases}
$$

틀린 믿음은 $B_a^{(t)} \neq s_{\text{world}}^{(t)}$인 상태로 정의된다.

**타당성.** Sally–Anne 과제에서 Sally는 공을 바구니에 넣고($B_{\text{Sally}}=$바구니) 방을 나간다. Anne이 공을 상자로 옮길 때($s_{\text{world}}=$상자) Sally는 관찰하지 못하므로 믿음이 유지된다($B_{\text{Sally}}=$바구니 $\neq$ 상자). 이 갱신 규칙만으로 틀린 믿음의 발생 조건이 정확히 포착된다. $\square$

### 분석 2 — 믿음 기반 행동 예측

**전제.** 합리적 에이전트는 목표를 향해 행동하되, 세계의 실제 상태가 아니라 *자기가 믿는* 상태에 근거해 행동한다.

**절차.** "공을 찾는다"는 목표를 가진 $a$의 탐색 행동 예측은

$$
\text{predict}(a) = \arg\max_{x} \; P(\text{목표 달성} \mid x, B_a) = B_a(s)
$$

즉 에이전트는 자기가 믿는 위치 $B_a(s)$에서 찾는다. 틀린 믿음 과제 통과 여부는 다음으로 판정된다.

$$
\text{ToM 보유} \iff \text{predict}(a) = B_a \neq s_{\text{world}} \;(\text{naive 답 거부})
$$

**타당성.** ToM 미보유자(또는 naive 모형)는 $\text{predict}(a)=s_{\text{world}}$(실제 위치)로 답한다 — 자기 지식을 타인에게 투사. ToM 보유자는 믿음으로 예측한다. 이 둘의 분기가 과제의 정답/오답을 가른다. $\square$

### 분석 3 — 2차 믿음의 재귀 구조

**전제.** "A는 B가 $s$를 믿는다고 생각한다"는 진술은, A가 *B의 관찰 이력*을 추적한 결과를 표상한 것이다.

**절차.** 1차 믿음 $B_a(s)$를 한 단계 중첩한다.

$$
B_A(B_B(s)) = \text{"A가 추적하는 'B가 마지막으로 관찰한 상태'"}
$$

A가 B의 관찰을 목격하지 못하면, A의 2차 믿음은 갱신되지 않아 B의 실제 1차 믿음과 갈라진다(2차 틀린 믿음).

$$
B_A(B_B(s)) \neq B_B(s) \quad (\text{2차 오귀인})
$$

**타당성.** Perner & Wimmer(1985)의 아이스크림 밴 과제에서, John은 Mary가 밴 이동을 목격한 것을 모른다. 따라서 John의 2차 믿음("Mary는 밴이 공원에 있다고 생각")은 Mary의 실제 1차 믿음("학교")과 어긋난다. 동일한 갱신 규칙의 중첩으로 2차 틀린 믿음이 정확히 산출된다. $\square$

### 분석 4 — 재귀 깊이와 인지 비용

**전제.** $k$차 믿음 추론은 $k$개의 중첩된 표상을 동시에 작업기억에 유지해야 한다.

**절차.** 깊이 $k$의 추론 비용을 분기 인자 $\beta>1$로 모형화한다.

$$
C(k) = C_0 \cdot \beta^{\,k-1}
$$

**타당성.** 1차 통과(4–5세)와 2차 통과(6–7세)의 연령 격차, 그리고 일상에서 3–4차 이상의 믿음 중첩("그는 내가 그녀가 안다고 생각한다고 믿는다")이 급격히 어려워지는 현상은, 비용의 지수적 증가($\beta \approx 2.3$일 때 5차 비용 $\approx 28 \times$ 1차)와 정합적이다. 깊이는 원리적 한계가 아니라 자원 한계로 제약된다. $\square$

## 🧪 구현과 검증

### 실험 1 — `TheoryOfMind` 클래스: Sally–Anne 1차 틀린 믿음

관찰 이력을 분리 추적하는 상태 머신을 구현한다. 핵심은 `move_unseen` — 세계는 바뀌되 목격하지 못한 에이전트의 믿음은 갱신되지 않는다.

```python
import numpy as np

class TheoryOfMind:
    """관찰 이력으로부터 에이전트의 믿음을 추적하고 행동을 예측한다.
    핵심: 믿음은 '마지막으로 관찰한 상태'이며 실제 세계 상태와 다를 수 있다.
    """
    def __init__(self):
        self.world_state = None          # 실제 세계 상태 (객관)
        self.beliefs = {}                # agent -> 그가 믿는 상태
        self.last_observed = {}          # agent -> 마지막 관찰 시점의 세계 상태

    def set_world(self, state):
        self.world_state = state

    def observe(self, agent, state):
        """agent가 세계의 현재 상태를 직접 관찰한다 -> 믿음 갱신."""
        self.beliefs[agent] = state
        self.last_observed[agent] = state

    def move_unseen(self, new_state, witnesses=()):
        """세계 상태가 바뀌되, witnesses에 없는 에이전트는 보지 못한다.
        보지 못한 에이전트의 믿음은 갱신되지 않는다 -> 틀린 믿음 발생.
        """
        self.world_state = new_state
        for agent in witnesses:
            self.beliefs[agent] = new_state
            self.last_observed[agent] = new_state

    def belief_of(self, agent):
        return self.beliefs.get(agent, None)

    def is_false_belief(self, agent):
        return self.beliefs.get(agent) != self.world_state

    def predict_action(self, agent):
        """행동 예측: 에이전트는 '실제 위치'가 아니라 '자기가 믿는 위치'에서 찾는다."""
        return self.beliefs.get(agent)


# ===== Sally-Anne 과제 =====
tom = TheoryOfMind()
tom.set_world("바구니")                       # 공은 처음 바구니에 있다
tom.observe("Sally", "바구니")               # Sally가 공을 바구니에 넣고 본다
tom.observe("Anne", "바구니")                # Anne도 본다
# Sally가 방을 나간다 -> Anne이 공을 상자로 옮긴다 (Sally는 못 봄)
tom.move_unseen("상자", witnesses=("Anne",))

print("=== Sally-Anne 1차 믿음 ===")
print(f"실제 공 위치      : {tom.world_state}")
print(f"Sally의 믿음      : {tom.belief_of('Sally')}")
print(f"Anne의 믿음       : {tom.belief_of('Anne')}")
print(f"Sally 틀린 믿음?  : {tom.is_false_belief('Sally')}")
print(f"Anne 틀린 믿음?   : {tom.is_false_belief('Anne')}")
print(f"예측: Sally는 어디서 찾는가 -> {tom.predict_action('Sally')}")
print(f"예측: Anne은 어디서 찾는가  -> {tom.predict_action('Anne')}")

def passes_false_belief_test(predicted_search, naive_search):
    """ToM 보유자는 믿음 기반 예측, 미보유자는 현실 기반(naive) 예측."""
    return predicted_search != naive_search

print(f"\n틀린 믿음 과제 통과(ToM 보유): "
      f"{passes_false_belief_test(tom.predict_action('Sally'), tom.world_state)}")
```

**실행 출력:**

```
=== Sally-Anne 1차 믿음 ===
실제 공 위치      : 상자
Sally의 믿음      : 바구니
Anne의 믿음       : 상자
Sally 틀린 믿음?  : True
Anne 틀린 믿음?   : False
예측: Sally는 어디서 찾는가 -> 바구니
예측: Anne은 어디서 찾는가  -> 상자

틀린 믿음 과제 통과(ToM 보유): True
```

Sally의 믿음(바구니)이 실제(상자)와 분리되어 유지되고, 행동 예측이 실제가 아니라 믿음을 따른다. "ToM 통과"의 판정 기준이 코드로 명료해진다 — naive 답(상자)을 거부하고 믿음 답(바구니)을 내놓는 것.

### 실험 2 — 재귀적 2차 틀린 믿음(아이스크림 밴)과 깊이별 비용

```python
class RecursiveToM:
    """재귀적 믿음 표상. 중첩 딕셔너리로 임의 차수의 믿음을 추적한다."""
    def __init__(self, world):
        self.world = world
        self.first = {}      # agent -> location (1차 믿음)
        self.second = {}     # (observer, target) -> location (2차 믿음)

    def observe_first(self, agent, loc):
        self.first[agent] = loc

    def observe_second(self, observer, target, loc):
        """observer가 target의 믿음을 (observer가 본 시점 기준으로) 표상한다."""
        self.second[(observer, target)] = loc

    def first_order(self, agent):
        return self.first.get(agent)

    def second_order(self, observer, target):
        return self.second.get((observer, target))


# Perner & Wimmer (1985) 아이스크림 밴 과제
tom = RecursiveToM(world="park")
tom.observe_first("John", "park")
tom.observe_first("Mary", "park")
tom.observe_second("John", "Mary", "park")    # 둘 다 함께 봤다

# 밴이 SCHOOL로 이동. Mary는 본다, John은 못 봄.
tom.world = "school"
tom.observe_first("Mary", "school")           # Mary의 1차 믿음 갱신
# John은 Mary의 갱신을 모름 -> second (John,Mary)는 갱신 안 됨 = "park"

print("=== 2차 틀린 믿음: 아이스크림 밴 ===")
print(f"실제 밴 위치                         : {tom.world}")
print(f"John의 1차 믿음(밴 위치)             : {tom.first_order('John')}")
print(f"Mary의 1차 믿음(밴 위치)             : {tom.first_order('Mary')}")
print(f"John이 생각하는 'Mary의 믿음'(2차)   : {tom.second_order('John','Mary')}")

john_2nd = tom.second_order("John", "Mary")
mary_actual = tom.first_order("Mary")
print(f"\nJohn의 2차 믿음이 틀렸는가? "
      f"(John 생각={john_2nd} vs Mary 실제={mary_actual}) -> {john_2nd != mary_actual}")
print(f"예측: John은 'Mary가 밴을 {john_2nd}에서 찾을 것'이라 예측")
print(f"하지만 실제 Mary는 {mary_actual}에서 찾는다 -> 2차 오귀인")

def reasoning_cost(depth, base=1.0, branch=2.3):
    """k차 믿음 추론의 인지 비용 ~ 지수적 증가 (작업기억 부하)."""
    return base * (branch ** (depth - 1))

print("\n=== 재귀 깊이별 추론 비용 (작업기억 부하 모델) ===")
for d in range(1, 6):
    print(f"  {d}차 믿음 비용 ≈ {reasoning_cost(d):.2f}")
```

**실행 출력:**

```
=== 2차 틀린 믿음: 아이스크림 밴 ===
실제 밴 위치                         : school
John의 1차 믿음(밴 위치)             : park
Mary의 1차 믿음(밴 위치)             : school
John이 생각하는 'Mary의 믿음'(2차)   : park

John의 2차 믿음이 틀렸는가? (John 생각=park vs Mary 실제=school) -> True
예측: John은 'Mary가 밴을 park에서 찾을 것'이라 예측
하지만 실제 Mary는 school에서 찾는다 -> 2차 오귀인

=== 재귀 깊이별 추론 비용 (작업기억 부하 모델) ===
  1차 믿음 비용 ≈ 1.00
  2차 믿음 비용 ≈ 2.30
  3차 믿음 비용 ≈ 5.29
  4차 믿음 비용 ≈ 12.17
  5차 믿음 비용 ≈ 27.98
```

2차 믿음이 1차와 같은 갱신 규칙의 중첩임이 드러난다 — John의 2차 표상은 자기가 *목격한 시점*에 고정되어 갱신되지 못하고, 그 결과 Mary의 실제 믿음과 어긋난다. 깊이별 비용의 지수적 증가는 2차 과제 통과가 1차보다 늦은 이유의 정량 모델이다.

### 반례와 경계

- **암묵적 ToM**: 시선 추적·기대 위반 패러다임은 15개월 영아도 틀린 믿음을 *암묵적으로* 추적함을 시사한다. 위 코드의 "통과/실패" 이분법은 명시적 언어 과제 기준이며, 암묵적 능력의 점진성을 포착하지 못한다.
- **믿음 = 마지막 관찰**은 단순화다: 인간은 추론(연역·소문·표정)으로도 타인의 믿음을 갱신한다. 코드의 갱신 규칙은 직접 관찰만 다룬다.
- **합리성 가정의 한계**: `predict_action`은 에이전트가 자기 믿음에 따라 합리적으로 행동한다고 가정한다. 충동·습관·자기기만은 이 예측을 벗어난다.

## 🌉 설명적 간극

✅ 도달: 틀린 믿음의 발생 조건(관찰 이력 분리), 믿음 기반 행동 예측, ToM 통과의 판정 기준, 2차 믿음의 재귀 구조, 깊이별 인지 비용의 정량화. ToM이 "마법"이 아니라 명시적 상태 추적임의 작동 증명.

❌ 도달 못 함: 코드의 `beliefs["Sally"]`는 한 문자열일 뿐, Sally가 *무언가를 믿는다는 것이 Sally에게 어떤 것인지*(믿음의 현상적·지향적 내용)는 담지 못한다. 알고리즘은 믿음의 *기능적 역할*(행동 예측)을 복제하지만, 믿음이 *느껴지는 방식*은 복제하지 않는다 — 부기가 곧 마음은 아니다.

## 🧬 횡단 원리

- **self-model**: 틀린 믿음 추론의 전제는 "자기 지식으로 타인의 믿음을 덮어쓰지 않는" 자타 분리다. 자기 모형과 타자 모형을 독립 슬롯으로 들고 있어야 ToM이 가능하다(→ self-model-distilled).
- **free-will-agency**: `predict_action`은 에이전트를 "믿음에 따라 합리적으로 행동하는 주체"로 모형화한다 — 지향적 자세(intentional stance)의 코드판.
- **meaning-mortality**: 기만과 서프라이즈는 타인의 믿음을 의도적으로 빚는 행위 — 타인의 내면 모형이 관계의 매개임을 보인다.
- **strange-loop**: $B_A(B_B(B_A(\dots)))$의 무한 중첩 가능성은 자기참조 고리의 사회적 형태 — "나는 그가 나를 어떻게 보는지를 본다"(→ L6 strange-loop).
- **IQ Phronesis Lab**: 협상·설득은 상대의 1차·2차 믿음을 추적하고 조형하는 실천 — 이 코드의 응용편.

## 🪞 1인칭

내가 친구에게 깜짝 선물을 준비할 때, 나는 머릿속에서 두 개의 세계를 동시에 굴린다. 하나는 실제 세계 — 선물은 옷장에 있다. 다른 하나는 친구의 세계 — 그는 아무것도 모른다. 나는 이 두 모형을 섞지 않도록 조심한다. 친구 앞에서 무심코 "옷장 열지 마"라고 말하면 그의 모형에 균열이 가기 때문이다. 이 부기를 의식적으로 굴리는 순간, 나는 ToM이 얼마나 적극적인 *작업*인지 느낀다.

그러나 코드를 다 짜고 출력을 확인한 뒤에도 무언가가 남는다. `beliefs["친구"] = "모름"`은 친구의 기대, 그가 상자를 열 때의 놀람, 그 놀람이 그에게 어떻게 느껴질지를 담지 못한다. 나는 그의 믿음의 *위치*를 추적했을 뿐, 그 믿음을 *사는 일*은 추적하지 못했다. 알고리즘이 정확할수록 이 간극은 오히려 또렷해진다 — 나는 그를 예측할 수 있지만, 그가 되는 것은 아니다.

## 📐 예측·반증

1. **예측**: 2차 믿음 과제 통과 연령은 1차보다 체계적으로 늦을 것이다(깊이별 비용 모델). *반증*: 2차를 1차와 동시에 또는 더 일찍 통과하면 재귀-비용 모델이 약화된다.
2. **예측**: 작업기억 부하를 인위적으로 늘리면(이중 과제) 고차 믿음 추론이 저차보다 더 크게 손상될 것이다. *반증*: 부하가 모든 차수에 균일하게 영향을 주면 깊이=비용 가설이 흔들린다.
3. **예측**: ToM 미보유 단계의 전형적 오답은 무작위가 아니라 *현실(naive) 위치*로 체계적으로 쏠릴 것이다(자기 지식 투사). *반증*: 오답이 현실/엉뚱한 위치에 무작위 분포하면 "자기 지식 덮어쓰기" 모형이 틀린다.

## 🤔 다음 질문

ToM 부기는 타인의 *믿음*(인지 상태)을 추적했다. 그런데 타인의 *감정* 추론은 어떤가 — 그것은 믿음처럼 이산적 슬롯이 아니라 연속적이고, "내가 그 감정을 겪어 봤는가"(공유 경험)에 정확도가 의존한다. 공유 경험과 공감 격차는 정확도에 *수치적으로* 어떻게 작용하는가? (→ [Ch7-02 공감 정확도 측정](./02-empathy-accuracy.md), 그리고 위 레이어 IQ Phronesis Lab의 타인 이해 실천)

---

> 🧩 **Principle** — 틀린 믿음 추론은 관찰 이력을 분리 추적해 "믿음 = 마지막 관찰"로 갱신하고 행동을 믿음에서 예측하는 명시적 상태 머신이며, 2차 믿음은 그 규칙의 재귀적 중첩이다.
> 🌉 **Boundary** — 코드는 믿음의 기능적 역할(행동 예측)을 복제하지만, 믿음이 그 에이전트에게 *어떤 것인지*는 담지 못한다 — 부기가 곧 마음은 아니다.
> 🪞 **Experience** — 깜짝 선물을 준비할 때 나는 실제 세계와 타인의 세계 두 모형을 동시에 굴리지만, 그의 믿음의 위치를 추적했을 뿐 그 믿음을 사는 일은 추적하지 못한다.

## 📝 연습문제

**기초.** `TheoryOfMind` 코드에서 `move_unseen`의 `witnesses` 인자가 ToM의 핵심을 어떻게 구현하는지 한 문장으로 설명하라.

<details><summary>해설</summary>
`move_unseen`은 세계 상태(`world_state`)는 무조건 갱신하되, `witnesses`에 포함된 에이전트의 믿음만 갱신한다. 목격하지 못한 에이전트의 믿음은 이전 값으로 유지되므로 `beliefs[agent] != world_state`, 즉 틀린 믿음이 발생한다. 이것이 "믿음 = 마지막으로 관찰한 상태"(분석 1)의 코드 구현이며, 자기 지식(실제 위치)으로 타인의 믿음을 자동 덮어쓰지 않는 것이 ToM의 본질이다.
</details>

**심화.** 아이스크림 밴 과제에서 "John의 2차 믿음이 틀렸다"가 성립하는 이유를, 1차 믿음과 2차 믿음의 갱신이 각각 *누구의 관찰에 의존하는지*로 형식화하라($B_A(B_B(s))$ 표기 사용).

<details><summary>해설</summary>
Mary의 1차 믿음 $B_{\text{Mary}}(s)$는 *Mary 자신의* 관찰로 갱신된다 — Mary가 밴 이동을 봤으므로 "school"로 갱신($B_{\text{Mary}}=$school). John의 2차 믿음 $B_{\text{John}}(B_{\text{Mary}}(s))$는 *John이 목격한* Mary의 관찰 이력으로 갱신된다 — John은 Mary가 이동을 보는 것을 목격하지 못했으므로 갱신되지 않아 "park"에 고정. 따라서 $B_{\text{John}}(B_{\text{Mary}}) = $ park $\neq$ school $= B_{\text{Mary}}$, 즉 2차 오귀인(분석 3). 핵심: 각 차수의 믿음은 *서로 다른 관찰자의 관찰 이력*에 의존하며, 관찰 이력이 어긋나는 지점에서 믿음이 갈라진다.
</details>

**논문 비평.** "4세 이전 아동은 ToM이 없다"는 주장이 명시적 틀린 믿음 과제와 암묵적(시선 추적) 패러다임에서 어떻게 갈리는지 논하고, 위 코드의 "통과/실패" 이분법이 무엇을 포착하고 무엇을 놓치는지 비평하라.

<details><summary>해설</summary>
명시적 언어 과제(Sally–Anne)에서는 4–5세 전후에 급격한 통과가 나타나지만, Onishi & Baillargeon(2005) 등 기대 위반·시선 추적 패러다임은 15개월 영아도 틀린 믿음에 부합하는 *암묵적* 기대를 보인다고 보고한다. 위 코드의 `passes_false_belief_test`는 "naive 답 거부"라는 *명시적·이산적* 기준으로, 언어·실행기능·억제 통제가 요구되는 과제 통과를 모형화한다(분석 2). 포착하는 것: 믿음/현실 분리의 논리적 핵심. 놓치는 것: (i) 암묵적 추적의 *점진성*(켜짐/꺼짐이 아니라 신뢰도의 연속), (ii) 명시적 실패가 ToM 부재인지 *수행 요구*(억제·언어)의 부재인지의 구별, (iii) 추론(직접 관찰 외)에 의한 믿음 갱신. 따라서 코드는 "ToM의 논리"를 보이되 "ToM의 발달 곡선"을 단순화한다.
</details>

---

<div align="center">

[◀ 이전: 타인 이해와 사랑](../ch6-understanding-errors/05-understanding-love.md) · [📚 README](../README.md) · [다음: 공감 정확도 측정 ▶](./02-empathy-accuracy.md)

</div>
