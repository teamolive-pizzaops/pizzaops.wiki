# Pizzaops table (ERD 대체)

## TABLE_LEAF
| LEAF_ID | BRANCH_ID | LEAF_NAME | DESCRIPTION | LEAF_POSITION | ITEM_STATUS_CODE | GOAL_DATE | FIRST_CREATE_DATETIME | FIRST_CREATE_USER_ID | LAST_MOD_DATETIME | LAST_MOD_USER_ID |
| :------ | :-------: | --------: | :---------- | :-----------: | :--------------: | :-------: | :-------------------- | :------------------- | :---------------- | :--------------- |
| L001 | B002 | 버섯 재배 | 독버섯이되라 | 1 | C | 2017-01-01 | 2017-01-01 | U0001 | 2017-01-01 | U0001 |
| L002 | B002 | 전갈 구입 | 독버섯 사료 | 3 | S | 2017-01-01 | 2017-01-01 | U0001 | 2017-01-01 | U0001 |
| L003 | B003 | 주택 판매 | 집을 팔아 차를 사자 | 2 | R | 2017-01-01 | 2017-01-01 | U0001 | 2017-01-01 | U0001 |

## TABLE_BRANCH
| BRANCH_ID | TREE_ID | BRANCH_NAME | DESCRIPTION | ITEM_STATUS_CODE | GOAL_DATE | FIRST_CREATE_DATETIME | FIRST_CREATE_USER_ID | LAST_MOD_DATETIME | LAST_MOD_USER_ID |
| :-------- | :-----: | ----------: | :---------- | :--------------: | :-------: | :-------------------- | :------------------- | :---------------- | :--------------- |
| B001 | T001 | 아군 영입 | 요리사 필요 | C | 2017-01-01 | 2017-01-01 | U0001 | 2017-01-01 | U0001 |
| B002 | T001 | 무기 구매 | 엑스칼리버 | C | 2017-01-01 | 2017-01-01 | U0001 | 2017-01-01 | U0001 |
| B003 | T002 | 예산 확보 | 구루구루 | C | 2017-01-01 | 2017-01-01 | U0001 | 2017-01-01 | U0001 |

## TABLE_TREE
| TREE_ID | USER_ID | TREE_NAME | DESCRIPTION | ITEM_STATUS_CODE | FIRST_CREATE_DATETIME | FIRST_CREATE_USER_ID | LAST_MOD_DATETIME | LAST_MOD_USER_ID |
| :------ | :-----: | --------: | :---------- | :--------------: | :-------------------- | :------------------- | :---------------- | :--------------- |
| T001 | U0001 | 우주정복 | 동료와함께 | C | 2017-01-01 | U0001 | 2017-01-01 | U0001 |
| T002 | U0002 | 자동차구매 | 부릉부릉 | S | 2017-01-01 | U0001 | 2017-01-01 | U0001 |


## COM_CLASS_CODE
| CLASS_CODE_NAME | DESCRIPTION | DELETE_YN |
| :-------------: | :-------: | :-------: |
| ITEM_STATUS_CODE | aaa | Y |
| USER_CLASS_CODE | bbb | Y |
| USER_STATUS_CODE | bbb | Y |

## COM_CODE
| CLASS_CODE_NAME | CODE_ID | CODE_NAME | DESCRIPTION | ORDER | DELETE_YN |
| :-------------: | :-----: | :-------: | :---: | :---: | :-------: |
| ITEM_STATUS_CODE | C | Current | aaaa | 1 | Y |
| ITEM_STATUS_CODE | S | Success | bbbb | 2 | Y |
| ITEM_STATUS_CODE | R | Remove | cccc | 3 | Y |
| ITEM_STATUS_CODE | T | Todo | dddd | 4 | Y |
| USER_CLASS_CODE | N | Normal | eeee | 1 | Y |
| USER_CLASS_CODE | S | Stop | ffff | 2 | Y |

