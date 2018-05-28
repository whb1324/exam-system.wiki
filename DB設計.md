# テーブル一覧
## カテゴリー・categories
・ID　id　int　pk/autoIncreament  
・カテゴリー名　category_name　varchar  
・順番　rank　int  
・作成時間　created　datetime　default:now  
・更新時間　updated　datetime  
・削除フラグ　del_flg　smallint　default:0  
## 問題・questions
・ID　id　int　pk/autoIncreament  
・カテゴリーID　category_id　int　fk(categories.id)  
・問題　question_title　longtext  
・作成時間　created　datetime　default:now  
・更新時間　updated　datetime  
・削除フラグ　del_flg　smallint　default:0  
## 解答・answers
・ID　id　int　pk/autoIncreament  
・問題ID　question_id　int　fk(questions.id)  
・選択　answer_choice　varchar  
・選択内容　answer_content　longtext  
・正解　right_answer　smallint  
・順番　rank　int  
・作成時間　created　datetime　default:now  
・更新時間　updated　datetime  
・削除フラグ　del_flg　smallint　default:0  
## コード・code
・ID　id　int　pk/autoIncreament  
・問題ID　question_id　int　fk(questions.id)  
・コード　code　longtext  
・順番　rank　int  
・作成時間　created　datetime　default:now  
・更新時間　updated　datetime  
・削除フラグ　del_flg　smallint　default:0  
## 回答詳細・answer_detail
・ID　id　int　pk/autoIncreament  
・問題ID　question_id　int　fk(questions.id)  
・正解　answers　varchar  
・回答詳細内容　answer_detail_content　longtext  
・作成時間　created　datetime　default:now  
・更新時間　updated　datetime  
・削除フラグ　del_flg　smallint　default:0  