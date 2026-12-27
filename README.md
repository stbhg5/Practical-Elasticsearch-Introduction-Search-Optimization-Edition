# Practical-Elasticsearch-Introduction--Search-Optimization-Edition-
실전에서 바로 써먹는 Elasticsearch 입문 (검색 최적화편)

<br/><br/>

<h2>1. Elasticsearch 기본 개념<h2/>
    <a href="https://stbhg5.tistory.com/1229">Elasticsearch 란? / Elasticsearch 주요 활용 사례</a><br/>
    <a href="https://stbhg5.tistory.com/1230">Elasticsearch 설치하기</a><br/>
    <a href="https://stbhg5.tistory.com/1231">Elasticsearch 작동 방식 / GUI 툴</a><br/>
    <a href="https://stbhg5.tistory.com/1232">GUI 툴로 Elasticsearch 훨씬 쉽게 조작하기 (feat. Kibana)</a><br/>
    <a href="https://stbhg5.tistory.com/1239">Elasticsearch의 기본 용어 정리 (인덱스, 도큐먼트, 매핑, 필드)</a><br/>
    <a href="https://stbhg5.tistory.com/1242">인덱스 생성하기 / 매핑 정의하기 / 도큐먼트 삽입하기</a><br/>
    <a href="https://stbhg5.tistory.com/1251">도큐먼트 저장, 조회, 수정, 삭제하기</a><br/>
    <br/><br/>

<h2>2. Spring Boot, Elasitcsearch를 활용해 CRUD 구현하기<h2/>
    <a href="https://stbhg5.tistory.com/1253">[실습] Spring Boot에 Elasitcsearch 연결하기 (feat. Spring Data Elasticsearch)</a><br/>
    <a href="https://stbhg5.tistory.com/1255">[실습] Elasticsearch를 활용해 CRUD API 만들기</a><br/>
    <br/><br/>

<h2>3. 기본 검색 기능 및 작동 원리<h2/>
    <a href="https://stbhg5.tistory.com/1257">단어의 순서가 바뀌어도 검색이 가능하다?!</a><br/>
    <a href="https://stbhg5.tistory.com/1258">[실습] Elasitcsearch의 검색 기능 테스트해보기</a><br/>
    <a href="https://stbhg5.tistory.com/1260">역인덱스(Inverted Index) 란?</a><br/>
    <a href="https://stbhg5.tistory.com/1262">[실습] 역인덱스(Inverted Index)를 활용한 데이터 조회</a><br/>
    <a href="https://stbhg5.tistory.com/1265">애널라이저(Analyzer) 란?</a><br/>
    <a href="https://stbhg5.tistory.com/1268">Elasticsearch에 기본값으로 설정되어 있는 애널라이저(Analyzer)</a><br/>
    <a href="https://stbhg5.tistory.com/1272">[실습] 애널라이저(Analyzer)가 토큰을 어떻게 나누는지 확인하는 방법</a><br/>
    <a href="https://stbhg5.tistory.com/1275">[실습] 대소문자 구분없이 검색하는 방법 (lowercase)</a><br/>
    <a href="https://stbhg5.tistory.com/1277">[실습] 검색할 때 필요없는 HTML 태그 제거하기 (html_strip)</a><br/>
    <a href="https://stbhg5.tistory.com/1280">[실습] 검색할 때 필요없는 불용어(a, an, the, or, but) 제거하기 (stop)</a><br/>
    <a href="https://stbhg5.tistory.com/1284">[실습] 단어의 형태(-ed, -ing, -s 등)에 상관없이 검색하는 방법 (stemmer)</a><br/>
    <a href="https://stbhg5.tistory.com/1287">[실습] 동의어로 검색하는 방법 (synonym)</a><br/>
    <br/><br/>

<h2>4. 한글에 최적화된 검색 기능<h2/>
    <a href="https://stbhg5.tistory.com/1289">한글(korean)이 제대로 검색되지 않는 현상</a><br/>
    <a href="https://stbhg5.tistory.com/1292">[실습] Nori Analyzer를 활용해 한글(korean)이 제대로 검색되게 만들기</a><br/>
    <a href="https://stbhg5.tistory.com/1295">[실습] 한글(korean)과 영어(english)가 섞인 글을 검색 가능하게 만들기</a><br/>
    <br/><br/>

<h2>5. 데이터의 저장 타입을 결정하는 매핑(Mapping)<h2/>
    <a href="https://stbhg5.tistory.com/1299">매핑(mapping)이란? / 데이터 타입(data type)</a><br/>
    <a href="https://stbhg5.tistory.com/1301">매핑(mapping)의 특이한 특징 (null 허용, Array 허용)</a><br/>
    <a href="https://stbhg5.tistory.com/1303">[실습] 저장할 데이터에 맞게 매핑 정의하기</a><br/>
    <br/><br/>

<h2>6. 자주 사용하는 검색 기능<h2/>
    <a href="https://stbhg5.tistory.com/1306">검색 키워드가 포함된 데이터를 조회하고 싶을 때 (match)</a><br/>
    <a href="https://stbhg5.tistory.com/1309">특정 값과 정확하게 일치하는 데이터를 조회하고 싶을 때 (term, terms)</a><br/>
    <a href="https://stbhg5.tistory.com/1312">2가지 이상의 조건을 만족시키는 데이터를 조회하고 싶을 때 (bool : filter, must)</a><br/>
    <a href="https://stbhg5.tistory.com/1316">[예제] filter와 must 구분해서 사용하기</a><br/>
    <a href="https://stbhg5.tistory.com/1319">특정 조건을 만족하지 않는 데이터를 조회하고 싶을 때 (bool : must_not)</a><br/>
    <a href="https://stbhg5.tistory.com/1322">숫자/날짜의 값에 대해 범위 조건으로 데이터를 조회하고 싶을 때 (range)</a><br/>
    <a href="https://stbhg5.tistory.com/1326">특정 조건을 만족하는 데이터 위주로 상위 노출 시키고 싶을 때 (bool : should)</a><br/>
    <a href="https://stbhg5.tistory.com/1329">[실습] 검색 결과 중 평점이 높고 좋아요 수가 많은 글을 상위에 노출시키고 싶은 경우</a><br/>
    <a href="https://stbhg5.tistory.com/1332">오타가 있더라도 유사한 단어를 포함한 데이터를 조회하고 싶을 때 (fuzziness)</a><br/>
    <a href="https://stbhg5.tistory.com/1335">여러 필드(ex. 제목, 내용)에서 검색 키워드가 포함된 데이터를 조회하고 싶을 때 (multi_match)</a><br/>
    <a href="https://stbhg5.tistory.com/1339">검색한 키워드를 하이라이팅 처리하고 싶을 때 (highlight)</a><br/>
    <a href="https://stbhg5.tistory.com/1340">페이지네이션 (Pagination), 정렬(Sorting)</a><br/>
    <a href="https://stbhg5.tistory.com/1343">하나의 필드에 text와 keyword 타입을 동시에 사용하고 싶을 때 (Multi Field)</a><br/>
    <a href="https://stbhg5.tistory.com/1345">검색 키워드를 일부 입력했을 때 검색어를 추천해주는 기능 (자동 완성 기능)</a><br/>
    <br/><br/>

<h2>7. [프로젝트] Elasticsearch로 쿠팡의 상품 검색 기능 구현하기<h2/>
    <a href="https://stbhg5.tistory.com/1349">프로젝트 설명 / 요구 사항 (상품 검색 기능, 자동 완성 기능)</a><br/>
    <a href="https://stbhg5.tistory.com/1350">기존 프로젝트 구조 살펴보기</a><br/>
    <a href="https://stbhg5.tistory.com/1353">인프라 아키텍처 설계하기</a><br/>
    <a href="https://stbhg5.tistory.com/1357">[실습] 인덱스 생성 / 매핑 정의 / 여러 필드에 걸쳐 검색하기</a><br/>
    <a href="https://stbhg5.tistory.com/1362">[실습] 대소문자 구분 없이 검색 / 단어 순서 상관없이 검색 / HTML 태그 섞이지 않게 검색</a><br/>
    <a href="https://stbhg5.tistory.com/1363">[실습] 한글, 영어 검색 / 동의어 기반 검색 / 필터링</a><br/>
    <a href="https://stbhg5.tistory.com/1365">[실습] 특정 조건 상위 노출 / 오타 허용 검색 / 하이라이팅 처리 / 페이지네이션</a><br/>
    <a href="https://stbhg5.tistory.com/1367">[실습] 자동 완성 기능</a><br/>
    <a href="https://stbhg5.tistory.com/1368">최종 쿼리 / 적용 전략 및 순서</a><br/>
    <a href="https://stbhg5.tistory.com/1371">[실습] Spring Boot에서 인덱스에 맞게 Document 정의하기</a><br/>
    <a href="https://stbhg5.tistory.com/1375">[실습] MySQL에 데이터 삽입/삭제 시 Elasticsearch에도 같이 반영되게 만들기</a><br/>
    <a href="https://stbhg5.tistory.com/1378">[실습] Spring Boot에서 Elasticsearch 활용해 자동완성 API 만들기</a><br/>
    <a href="https://stbhg5.tistory.com/1380">[실습] Spring Boot에서 Elasticsearch 활용해 검색 API 만들기</a><br/>
    <br/><br/>

<h2>8. Elastic Cloud를 활용해 현업처럼 Elasticsearch 구축해보기<h2/>
    <a href="https://stbhg5.tistory.com/1382">현업에서는 Elasticsearch를 직접 구축해서 쓰진 않나요?</a><br/>
    <a href="https://stbhg5.tistory.com/1383">AWS Opensearch vs Elastic Cloud</a><br/>
    <a href="https://stbhg5.tistory.com/1385">[실습] Elastic Cloud에서 Elasticsearch 생성하기 (+ 가입하기)</a><br/>
    <a href="https://stbhg5.tistory.com/1387">[실습] Spring Boot에 Elasitc Cloud의 Elasticsearch 연결하기</a><br/>
    <a href="https://stbhg5.tistory.com/1388">[보충 강의] 비용 나가지 않게 Elastic Cloud 리소스 정리하기</a><br/>
    <br/><br/>
