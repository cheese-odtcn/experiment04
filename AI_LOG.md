# AI_LOG

## 需求澄清
请填写本人分析与真实证据。

## 建议与决策
请填写本人分析与真实证据。

## 失败与修复
FFFFFFFFFFFF                                                                                                     [100%]
====================================================== FAILURES =======================================================
_____________________________________________________ test_local ______________________________________________________

    def test_local():
>       assert resolve('1008','1001',USERS,ROUTES)=={'kind':'LOCAL','target':'1008'}
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

grading\test_routing.py:5:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

digits = '1008', caller = '1001', users = ['1001', '1002', '1003', '1004', '1005', '1006', ...]
routes = [{'prefix': '9', 'length': 4, 'group': 'OUT'}]

    def resolve(digits, caller, users, routes):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\routing.py:5: NotImplementedError
_____________________________________________________ test_prefix _____________________________________________________

    def test_prefix():
>       assert all(resolve(d,'1001',USERS,ROUTES)['kind']=='INCOMPLETE' for d in ['', '1','10','100','9','90','900'])
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

grading\test_routing.py:7:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
grading\test_routing.py:7: in <genexpr>
    assert all(resolve(d,'1001',USERS,ROUTES)['kind']=='INCOMPLETE' for d in ['', '1','10','100','9','90','900'])
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

digits = '', caller = '1001', users = ['1001', '1002', '1003', '1004', '1005', '1006', ...]
routes = [{'prefix': '9', 'length': 4, 'group': 'OUT'}]

    def resolve(digits, caller, users, routes):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\routing.py:5: NotImplementedError
____________________________________________________ test_invalid _____________________________________________________

    def test_invalid():
>       assert all(resolve(d,'1001',USERS,ROUTES)['kind']=='INVALID' for d in ['7','1009','90011','9x01','１００２'])
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

grading\test_routing.py:9:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
grading\test_routing.py:9: in <genexpr>
    assert all(resolve(d,'1001',USERS,ROUTES)['kind']=='INVALID' for d in ['7','1009','90011','9x01','１００２'])
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

digits = '7', caller = '1001', users = ['1001', '1002', '1003', '1004', '1005', '1006', ...]
routes = [{'prefix': '9', 'length': 4, 'group': 'OUT'}]

    def resolve(digits, caller, users, routes):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\routing.py:5: NotImplementedError
______________________________________________________ test_self ______________________________________________________

    def test_self():
>       assert resolve('1001','1001',USERS,ROUTES)['kind']=='SELF_CALL'
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

grading\test_routing.py:11:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

digits = '1001', caller = '1001', users = ['1001', '1002', '1003', '1004', '1005', '1006', ...]
routes = [{'prefix': '9', 'length': 4, 'group': 'OUT'}]

    def resolve(digits, caller, users, routes):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\routing.py:5: NotImplementedError
____________________________________________________ test_longest _____________________________________________________

    def test_longest():
        routes=ROUTES+[{'prefix':'90','length':4,'group':'SPECIAL'}]
>       assert resolve('9001','1001',USERS,routes)['group']=='SPECIAL'
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

grading\test_routing.py:14:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

digits = '9001', caller = '1001', users = ['1001', '1002', '1003', '1004', '1005', '1006', ...]
routes = [{'prefix': '9', 'length': 4, 'group': 'OUT'}, {'prefix': '90', 'length': 4, 'group': 'SPECIAL'}]

    def resolve(digits, caller, users, routes):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\routing.py:5: NotImplementedError
___________________________________________________ test_configured ___________________________________________________

    def test_configured():
>       assert resolve('2002','2001',['2001','2002'],[])['kind']=='LOCAL'
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

grading\test_routing.py:16:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

digits = '2002', caller = '2001', users = ['2001', '2002'], routes = []

    def resolve(digits, caller, users, routes):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\routing.py:5: NotImplementedError
____________________________________________________ test_acquire _____________________________________________________

    def test_acquire():
>       p=ResourcePool();assert p.acquire('A',['u1','u2']);assert p.owners=={'u1':'A','u2':'A'}
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^

grading\test_resources.py:5:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <src.resources.ResourcePool object at 0x000001C5FC5601A0>, call_id = 'A', keys = ['u1', 'u2']

    def acquire(self, call_id, keys):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\resources.py:10: NotImplementedError
_____________________________________________________ test_atomic _____________________________________________________

    def test_atomic():
>       p=ResourcePool();p.acquire('A',['u2']);assert not p.acquire('B',['u1','u2']);assert p.owners=={'u2':'A'}
                         ^^^^^^^^^^^^^^^^^^^^^

grading\test_resources.py:7:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <src.resources.ResourcePool object at 0x000001C5FC4F3B10>, call_id = 'A', keys = ['u2']

    def acquire(self, call_id, keys):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\resources.py:10: NotImplementedError
_______________________________________________ test_idempotent_acquire _______________________________________________

    def test_idempotent_acquire():
>       p=ResourcePool();p.acquire('A',['u1']);assert p.acquire('A',['u1']);assert len(p.owners)==1
                         ^^^^^^^^^^^^^^^^^^^^^

grading\test_resources.py:9:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <src.resources.ResourcePool object at 0x000001C5FC4F3D90>, call_id = 'A', keys = ['u1']

    def acquire(self, call_id, keys):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\resources.py:10: NotImplementedError
_______________________________________________ test_release_owner_only _______________________________________________

    def test_release_owner_only():
>       p=ResourcePool();p.acquire('A',['u1']);p.acquire('B',['u2']);assert p.release('A')==1;assert p.owners=={'u2':'B'}
                         ^^^^^^^^^^^^^^^^^^^^^

grading\test_resources.py:11:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <src.resources.ResourcePool object at 0x000001C5FC49FA80>, call_id = 'A', keys = ['u1']

    def acquire(self, call_id, keys):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\resources.py:10: NotImplementedError
_________________________________________________ test_release_twice __________________________________________________

    def test_release_twice():
>       p=ResourcePool();p.acquire('A',['u1']);assert p.release('A')==1;assert p.release('A')==0
                         ^^^^^^^^^^^^^^^^^^^^^

grading\test_resources.py:13:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <src.resources.ResourcePool object at 0x000001C5FC49F6F0>, call_id = 'A', keys = ['u1']

    def acquire(self, call_id, keys):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\resources.py:10: NotImplementedError
_________________________________________________ test_duplicate_keys _________________________________________________

    def test_duplicate_keys():
        p=ResourcePool()
>       with pytest.raises(ValueError):p.acquire('A',['u1','u1'])
                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^

grading\test_resources.py:16:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <src.resources.ResourcePool object at 0x000001C5FC47AE70>, call_id = 'A', keys = ['u1', 'u1']

    def acquire(self, call_id, keys):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\resources.py:10: NotImplementedError
=============================================== short test summary info ===============================================
FAILED grading/test_routing.py::test_local - NotImplementedError: 请完成实验四任务
FAILED grading/test_routing.py::test_prefix - NotImplementedError: 请完成实验四任务
FAILED grading/test_routing.py::test_invalid - NotImplementedError: 请完成实验四任务
FAILED grading/test_routing.py::test_self - NotImplementedError: 请完成实验四任务
FAILED grading/test_routing.py::test_longest - NotImplementedError: 请完成实验四任务
FAILED grading/test_routing.py::test_configured - NotImplementedError: 请完成实验四任务
FAILED grading/test_resources.py::test_acquire - NotImplementedError: 请完成实验四任务
FAILED grading/test_resources.py::test_atomic - NotImplementedError: 请完成实验四任务
FAILED grading/test_resources.py::test_idempotent_acquire - NotImplementedError: 请完成实验四任务
FAILED grading/test_resources.py::test_release_owner_only - NotImplementedError: 请完成实验四任务
FAILED grading/test_resources.py::test_release_twice - NotImplementedError: 请完成实验四任务
FAILED grading/test_resources.py::test_duplicate_keys - NotImplementedError: 请完成实验四任务
12 failed in 0.47s
基线运行：pytest grading/test_routing.py grading/test_resources.py -q
结果：12 failed，原因是 routing.resolve 尚未实现（NotImplementedError）。


PS C:\Users\53490\Desktop\experiment04> .venv\Scripts\python.exe -m pytest student_tests/test_routing_edge.py -q
F                                                                                                                [100%]
====================================================== FAILURES =======================================================
____________________________________ test_prefix_but_not_full_length_is_incomplete ____________________________________

    def test_prefix_but_not_full_length_is_incomplete():
        users = {"1001", "1002"}
        routes = [{"prefix": "9", "length": 4, "group": "OUT"}]
>       result = resolve("90", "1001", users, routes)
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

student_tests\test_routing_edge.py:6:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

digits = '90', caller = '1001', users = {'1001', '1002'}, routes = [{'prefix': '9', 'length': 4, 'group': 'OUT'}]

    def resolve(digits, caller, users, routes):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\routing.py:5: NotImplementedError
=============================================== short test summary info ===============================================
FAILED student_tests/test_routing_edge.py::test_prefix_but_not_full_length_is_incomplete - NotImplementedError: 请完成实验四任务
1 failed in 0.21s


PS C:\Users\53490\Desktop\experiment04> .venv\Scripts\python.exe -m pytest student_tests/test_partial_acquire.py -q
FF                                                                                                               [100%]
====================================================== FAILURES =======================================================
__________________________________ test_partial_failure_leaves_no_partial_occupation __________________________________

    def test_partial_failure_leaves_no_partial_occupation():
        pool = ResourcePool()
>       assert pool.acquire("C1", ["trunk:T1"]) is True
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

student_tests\test_partial_acquire.py:6:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <src.resources.ResourcePool object at 0x000001E5C4143380>, call_id = 'C1', keys = ['trunk:T1']

    def acquire(self, call_id, keys):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\resources.py:10: NotImplementedError
____________________________________ test_release_only_own_and_repeat_returns_zero ____________________________________

    def test_release_only_own_and_repeat_returns_zero():
        pool = ResourcePool()
>       assert pool.acquire("C1", ["user:1001", "trunk:T1"]) is True
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

student_tests\test_partial_acquire.py:15:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <src.resources.ResourcePool object at 0x000001E5C41C5950>, call_id = 'C1', keys = ['user:1001', 'trunk:T1']

    def acquire(self, call_id, keys):
        """按README中的接口约定与验收场景实现。"""
>       raise NotImplementedError('请完成实验四任务')
E       NotImplementedError: 请完成实验四任务

src\resources.py:10: NotImplementedError
=============================================== short test summary info ===============================================
FAILED student_tests/test_partial_acquire.py::test_partial_failure_leaves_no_partial_occupation - NotImplementedError: 请完成实验四任务
FAILED student_tests/test_partial_acquire.py::test_release_only_own_and_repeat_returns_zero - NotImplementedError: 请完成实验四任务
2 failed in 0.23s
## 验证证据
请填写本人分析与真实证据。
