# B tree
### 개요
problomes of unbalanced tree
- 이진 트리가 한쪽으로 치우쳐 있으면(worst case) 검색 시, 선형 검색을 하는것과 동일한 비용이 들어 비효율적이다.
- 이것을 B-Tree로 문제점 개선

### 정의
- 데이터를 정렬하여 탐색, 삽입, 삭제 및 순차 접근이 가능하도록 유지하는 트리형 자료구조 \
(B는 Balance의 의미이며, leaf node가 한쪽 방향으로 쏠리는(skewed) 현상이 적음) 
- 한 노드에 여러개의 엔트리를 포함할 수 있는 트리
- self-balancing tree (트리의 균형을 자동으로 맞춘다.)
- 시간 복잡도 : `항상 O(logN)`

### 장/단점
**장점**
- 노드 삽입/삭제 후에도 트리 균형을 유지하여 항상 동일한 검색 속도를 보장한다.

**단점**
- 삽입/삭제 시 트리의 균형을 유지하기 위해서 연산이 수행되어야한다.

### 특징
- 각 노드는 1/2이상 채워져야하며, 모든 leaf node는 같은 level에 있음 (균형트리)
- 탐색, 추가, 삭제는 root node로부터 시작함
- 노드 내 값은 오름차순 유지
- 공백이거나 높이가 1 이상인 m-원 탐색 트리 (m-way search tree)
- 루트와 리프를 제외한 내부 노드는 최소 m/2개, 최대 m개의 서브트리를 가지며, 적어도 m/2-1개의 키 값을 가짐 \
 -> 적어도 반 이상이 키 값으로 채워져 있어야 함
- 루트는 그 자체가 리프가 아닌 이상 적어도 두 개의 서브트리 가짐

(++)

1) MINIMUM : 한 노드가 가져야 하는 엔트리의 최소 개수
 2) 루트 노드는 최소 한개 엔트리를 가진다. (만약 자식이 없으면 엔트리가 없을 수 있다. / maximum이하의 노드를 가질 수 있다.)
     --> 루트 노드는 최소 2개 이상의 가진다. (최소 1개의 엔트리 +1개 = 루트 노드가 가질 수 있는 최소 자식 수) 
 3) 루트 노드를 제외한 모든 노드들은 최소 MINIMUM개의 엔트리를 가져야 한다.
 4) 한 노드가 가질 수 있는 최대 엔트리 수(maxiMum)는 MINIMUM의 2배 이다.
 5) 리프 노드가 아닌 자식을 가진 노드들은 자기가 가진 엔트리수+1개의 자식(subtree)을 가져야 한다.
 6) 노드의 i번째 엔트리의 값은 그 노드의 i번째 subtree의 모든 엔트리 값보다 크다.
     노드의 i번째 엔트리의 값은 그 노드의 i+1번째 subtree의 모든 엔트리 값보다 작다. 
 7) 모든 리프 노드들은 같은 depth를 가진다.
 8) 내부의 엔트리는 항상 정렬된 상태로 유지된다.

![](http://postfiles2.naver.net/MjAxNzA0MjVfMTE4/MDAxNDkzMTEzMjM1NDQ0.slzPjRpao_nfYHeGp7ERbEOaycD_5t5B-Fb-cDMET88g.ZcbzK-emFUFBXez8z7MVAUhwym3biUJnrslRnCwHxgUg.PNG.take_her_to_the_moon/image.png?type=w966)
# B+ tree

# B* tree