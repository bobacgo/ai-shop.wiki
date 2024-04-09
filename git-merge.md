# 项目中 git 分支维护

假如有三套部署环境 (dev(自测、前后端联调)、test(测试环境)、prod(线上环境))

- dev -> develop 分支
- test -> test 分支
- prod -> release-xx 最新版本

`hotfix-release-xx` 和 `feature-xx` 这个分支是同时进行的(比如两周内一个版本), 它们不需要互相合并,会汇聚到上层(develop、test-uat)合并, 都是临时分支发布后删除. 版本锁定后, 再从 test-uat 新建 下一个分支(包括 hotfix、feature).

1. hotfix-release-xx (修复线上bug) 比 feature-xx 小一个版本号,跟着最新的线上版本同步.
2. feature-xx (下一个版本的需求开发) 

`test-uat` 一般都是测试通过后的功能才允许合并(这个分支可以做 code review)

`release-xx` 旧的 release 分支可以打 tag

<img width="774" alt="image" src="https://github.com/gogoclouds/gogo-services/assets/37873776/94b4979c-3c96-4c9f-b84a-6cff2e9b467d">
