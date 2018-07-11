CREATE TABLE `user_info` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `user_name` varchar(50) DEFAULT ' ' COMMENT '用户名',
  `user_sex` varchar(50) DEFAULT ' ' COMMENT '用户性别：1：男  2：女',
  `isMarry` varchar(50) DEFAULT ' ' COMMENT '是否结婚：1：是  2：否',
  `work_num` varchar(50) DEFAULT ' ' COMMENT '做家务次数',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
