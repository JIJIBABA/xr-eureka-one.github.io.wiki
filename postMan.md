{
    "baseConfigInfo":{
        
    },
    "name":"测试手动指标3",
    "enName":"testManualIndicatorthree",
    "granularities":[["销售ID"]],
    "defaultValue":0,
    "dependIndicatorNameList":["当月套代买增量高于千六消费毛收入"],
    "description":"测试",
    "businessScene":"销售提成-地面",
    "onlineTime":1610348098801,
    "forceAdd":false,
    "calFormula":"[{\"calculateSql\":\"INSERT OVERWRITE TABLE al_catering.accu_selfhelp_mem_receive_amt_661dd92dd1c5dd29 PARTITION(partition_date = '2020-12-31', version = -1610076635968 ) select bd_id,orderitem_id,org_unit_id,org_unit_rank,poi_id, sum(receive_amt)  from mart_catering.app_salers_shenji_bonus_precharge_receive_orderitem_d where partition_date between '2020-12-01' and '2020-12-31' and job_role in ('BD') and team_id in (2) and poi_tag in (7,8) and precharge_product_type in ('selfhelp_mem') and selfhelp_mem_type in (1,2) and receive_refund_amt &gt; 0 group by bd_id,orderitem_id,org_unit_id,org_unit_rank,poi_id\",\"createTableSql\":\"CREATE TABLE IF NOT EXISTS `al_catering.accu_selfhelp_mem_receive_amt_661dd92dd1c5dd29` ( `bd_id` BIGINT COMMENT '销售ID',`orderitem_id` BIGINT COMMENT '订单项ID',`org_unit_id` BIGINT COMMENT '战区ID',`org_unit_rank` STRING COMMENT '战区等级',`poi_id` BIGINT COMMENT '门店ID', `accu_selfhelp_mem_receive_amt` DECIMAL(20,6) ) PARTITIONED BY(partition_date string COMMENT '日期分区字段(格式2017-01-01)', version BIGINT COMMENT '版本号分区')  STORED AS ORC \",\"granularity\":\"bd_id,orderitem_id,org_unit_id,org_unit_rank,poi_id\"}]"
}


需要注意的是当有参数是String 类型，它本身又是JSONString.tosString()转过来的用\进行转译


2.当传的参数是List时，参数形式如下
    [
        {"bgType":"DC","groupName":"AA","name":"test1"},
        {"bgType":"DZ","groupName":"BB","name":"test2"}
    
    ]