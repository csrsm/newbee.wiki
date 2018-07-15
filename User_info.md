CREATE TABLE `user_info` (
  `user_id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '用户表主键',
  `user_wxid` bigint(20) DEFAULT NULL COMMENT '微信号',
  `user_name` varchar(300) DEFAULT NULL COMMENT '用户名称',
  `d_joindate` timestamp NULL DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP COMMENT '加入日期',
  PRIMARY KEY (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

