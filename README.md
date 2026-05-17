# SDVX DB Bundle

이 묶음은 이 대화에서 만든 SOUND VOLTEX용 DB/인덱스 모음입니다.

## 추천 사용 순서
1. 17레벨 이상 곡/채보 조회: `songsv1.3.6_lv17plus.min.json`
2. 상수별 후보 빠른 확인: `sdvx_level_index_17.0-20.9.min.json` 또는 `sdvx_level_index_18.0-20.9.min.json`
3. 원본 DB의 정확한 채보 접근: `sdvx_level_pointer_index_*.min.json`
4. 16 이하나 전체 카탈로그가 필요할 때만 `songsv1.3.6.json`

## 메모
- `level`의 소수점 값은 SDVX INDEX의 퍼펙트 난이도 참고값입니다.
- 추천은 목표 점수, 커뮤니티 체감평, 암기 요소, 초견살 여부를 같이 봐야 합니다.
- 포인터 인덱스의 `songIndex/difficultyIndex`는 `sourceSha256`이 같은 `songsv1.3.6_lv17plus.json`에서만 안전합니다.
