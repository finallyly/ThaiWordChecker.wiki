Welcome to the ThaiWordChecker wiki!<br>
* this is a thai sentence grammar check program based on EarleyTommita;<br>
* I implement the EarleyTommita code from bottom up, currently it has some efficiency issues, the thai sentence should be less than 30 unicodes. <br>
* how to use the code <br>
1. sh build.sh <br>
2. make <br>
3. OffLineParserUtilityEx will be generated in ThaiWordChecker/EarleyTomitta/bin <br>
4. put rule.txt rule_low.txt terminals.txt Nonterms.txt OffLineParserUtilityEx and run.sh in the same folder, the test file is thai.test.txt<br>
5. after sh run.sh which contains  code "./OffLineParserUtilityEx thai.test.txt  thai.test.splitEX.txt lrinfo.txt",final result is like this<br>

word\tsyllable\trules\tparseTree<br>
macs-MacBook-Air:exe mac$ head -5 thai.test.splitEX.txt<br>
มีเดียวิกิ	ม,ี#เ,ด,ี,ย#ว,ิ#ก,ิ	co,vo4#help7,co,vo4,help8#co,vo4#co,vo4	Stcc[Stcc[Stcc[Stcc[tcc[co[ม]vo4[ี]]]tcc[help7[เ]co[ด]vo4[ี]help8[ย]]]tcc[co[ว]vo4[ิ]]]tcc[co[ก]vo4[ิ]]]<br>
วิศวกรรมคอมพิวเตอร์	ว,ิ#ศ#ว#ก#ร#ร#ม#ค#อ#ม#พ,ิ#ว#เ,ต#อ#ร,์	co,vo4#co#co#co#co#co#co#co#co#co#co,vo4#co#vo2,co#co#co,help13	Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[tcc[co[ว]vo4[ิ]]]tcc[co[ศ]]]tcc[co[ว]]]tcc[co[ก]]]tcc[co[ร]]]tcc[co[ร]]]tcc[co[ม]]]tcc[co[ค]]]tcc[co[อ]]]tcc[co[ม]]]tcc[co[พ]vo4[ิ]]]tcc[co[ว]]]tcc[vo2[เ]co[ต]]]tcc[co[อ]]]tcc[co[ร]help13[์]]]<br>
ประวัติของชื่อ	ป#ร,ะ#ว,ั,ต,ิ#ข#อ#ง#ช,ื,่,อ	co#co,vo1#co,help20,co,help17#co#co#co#co,vo3,ton,co	Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[tcc[co[ป]]]tcc[co[ร]vo1[ะ]]]tcc[co[ว]help20[ั]co[ต]help17[ิ]]]tcc[co[ข]]]tcc[co[อ]]]tcc[co[ง]]]tcc[co[ช]vo3[ื]ton[่]co[อ]]]<br>
พันธุ์ทิพย์พลาซ่า	พ,ั,น#ธ,ุ,์#ท,ิ#พ#ย,์#พ#ล,า#ซ,่,า	co,vo3,co#co,help14,help13#co,vo4#co#co,help13#co#co,vo1#co,ton,vo1	Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[tcc[co[พ]vo3[ั]co[น]]]tcc[co[ธ]help14[ุ]help13[์]]]tcc[co[ท]vo4[ิ]]]tcc[co[พ]]]tcc[co[ย]help13[์]]]tcc[co[พ]]]tcc[co[ล]vo1[า]]]tcc[co[ซ]ton[่]vo1[า]]]<br>
นอกจากนี้	น#อ#ก#จ,า#ก#น,ี,้	co#co#co#co,vo1#co#co,vo4,ton	Stcc[Stcc[Stcc[Stcc[Stcc[Stcc[tcc[co[น]]]tcc[co[อ]]]tcc[co[ก]]]tcc[co[จ]vo1[า]]]tcc[co[ก]]]tcc[co[น]vo4[ี]ton[้]]]<br>
* thai grammar rules<br>
Nonterminals:5<br>
terminals:38<br>
rule:69<br>
vocabulary:163<br>