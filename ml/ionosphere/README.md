## Test data
https://www.kaggle.com/datasets/codeaesthete/ionosphere-data

## Setup env

```bash
PYTHON_ENV_DIR=/app/python3.8
conda create -p $PYTHON_ENV_DIR python=3.8
conda install -p $PYTHON_ENV_DIR pandas matplotlib==3.7.2 fastparquet flask gunicorn scikit-learn==1.3.0 scikit-learn-intelex tensorflow=2.12 pytorch=1.13.1 torchvision ipykernel
$PYTHON_ENV_DIR/bin/pip install hdfs impyla simplejson mlxtend==0.23.1 seaborn==0.13.0 shap==0.44.1 pyarrow==16.1.0 sqlalchemy lightfm==1.17 lightgbm==4.3.0 xgboost==2.0.3 oss2
```


```sql
CREATE TABLE IF NOT EXISTS ionosphere (
    feature1  DOUBLE,
    feature2  DOUBLE,
    feature3  DOUBLE,
    feature4  DOUBLE,
    feature5  DOUBLE,
    feature6  DOUBLE,
    feature7  DOUBLE,
    feature8  DOUBLE,
    feature9  DOUBLE,
    feature10 DOUBLE,
    feature11 DOUBLE,
    feature12 DOUBLE,
    feature13 DOUBLE,
    feature14 DOUBLE,
    feature15 DOUBLE,
    feature16 DOUBLE,
    feature17 DOUBLE,
    feature18 DOUBLE,
    feature19 DOUBLE,
    feature20 DOUBLE,
    feature21 DOUBLE,
    feature22 DOUBLE,
    feature23 DOUBLE,
    feature24 DOUBLE,
    feature25 DOUBLE,
    feature26 DOUBLE,
    feature27 DOUBLE,
    feature28 DOUBLE,
    feature29 DOUBLE,
    feature30 DOUBLE,
    feature31 DOUBLE,
    feature32 DOUBLE,
    feature33 DOUBLE,
    feature34 DOUBLE,
    label STRING
);

CREATE TABLE IF NOT EXISTS ionosphere_prob (
    prob  DOUBLE
) PARTITIONED BY (dt STRING);


```