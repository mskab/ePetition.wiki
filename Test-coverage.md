### :white_check_mark: Result of Pytest Coverage

---------- coverage: platform linux, python 3.10.0-final-0 -----------
| Name | Stmts | Miss | Cover |
| :--- | ----: | ---: | ----: |
| api/core/config.py| 20| 0| 100%|
| api/core/hashing.py| 9| 0| 100%|
| api/core/jwt.py| 7| 0| 100%|
| api/db/base.py| 5| 0| 100%|
| api/db/base_class.py| 2| 0| 100%|
| api/db/models/complaint.py| 28| 0| 100%|
| api/db/models/decision_maker.py| 12| 0| 100%|
| api/db/models/petition.py| 30| 0| 100%|
| api/db/models/petition_decision_maker.py| 3| 0| 100%|
| api/db/models/supporter_petitions.py| 3| 0| 100%|
| api/db/models/user.py| 16| 0| 100%|
| api/db/repository/auth.py| 28| 1| 96%|
| api/db/repository/complaint.py| 39| 12| 69%|
| api/db/repository/decision_maker.py| 41| 3| 93%|
| api/db/repository/petition.py| 100| 57| 43%|
| api/db/repository/user.py| 54| 4| 93%|
| api/db/session.py| 12| 4| 67%|
| api/main.py| 20| 20| 0%|
| api/routes/auth.py| 24| 0| 100%|
| api/routes/base.py| 8| 0| 100%|
| api/routes/complaint.py| 34| 3| 91%|
| api/routes/decision_maker.py| 33| 1| 97%|
| api/routes/petition.py| 55| 19| 65%|
| api/routes/user.py| 51| 9| 82%|
| api/schemas/common.py| 5| 0| 100%|
| api/schemas/complaint.py| 19| 0| 100%|
| api/schemas/decision_maker.py| 16| 0| 100%|
| api/schemas/jwt.py| 9| 0| 100%|
| api/schemas/petition.py| 35| 0| 100%|
| api/schemas/user.py| 26| 0| 100%|
| api/tests/conftest.py| 57| 0| 100%|
| api/tests/test_routes/test_auth.py| 65| 0| 100%|
| api/tests/test_routes/test_complaint.py| 74| 0| 100%|
| api/tests/test_routes/test_decision_maker.py| 83| 0| 100%|
| api/tests/test_routes/test_petition.py| 67| 0| 100%|
| api/tests/test_routes/test_user.py| 111| 0| 100%|
| api/tests/utils/common.py| 6| 0| 100%|
| api/tests/utils/constants.py| 8| 0| 100%|
| api/tests/utils/requests.py| 7| 0| 100%|
| api/tests/utils/users.py| 30| 0| 100%|
| TOTAL| 1252| 133| 89%|

~ 26 passed in 28.81s ~