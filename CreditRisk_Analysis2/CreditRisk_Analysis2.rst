.. code:: ipython3

    # Importing necessary libraries and cleaned data.

.. code:: ipython3

    import pandas as pd
    import seaborn as sns
    import matplotlib.pyplot as plt
    %matplotlib inline
    df_cleaned = pd.read_csv('df_previous_cleaned.csv')

.. code:: ipython3

    # Filtering for numeric columns only.

.. code:: ipython3

    numeric_df = df_cleaned.select_dtypes(include=['number'])

.. code:: ipython3

    # Calculate the correlation matrix on the filtered data.

.. code:: ipython3

    correlation_matrix = numeric_df.corr()
    print(correlation_matrix)


.. parsed-literal::

                               SK_ID_PREV  SK_ID_CURR  AMT_ANNUITY  \
    SK_ID_PREV                   1.000000   -0.000321    -0.005462   
    SK_ID_CURR                  -0.000321    1.000000     0.000453   
    AMT_ANNUITY                 -0.005462    0.000453     1.000000   
    AMT_APPLICATION              0.003302    0.000280     0.824023   
    AMT_CREDIT                   0.003659    0.000194     0.832813   
    AMT_DOWN_PAYMENT            -0.007224   -0.000072     0.071283   
    AMT_GOODS_PRICE              0.003288    0.000293     0.824079   
    HOUR_APPR_PROCESS_START     -0.002652    0.002842    -0.005264   
    NFLAG_LAST_APPL_IN_DAY      -0.002828    0.000098     0.004065   
    RATE_DOWN_PAYMENT           -0.015673    0.000629    -0.092970   
    RATE_INTEREST_PRIMARY       -0.002987    0.002031    -0.023621   
    RATE_INTEREST_PRIVILEGED    -0.003802    0.001177    -0.027416   
    DAYS_DECISION                0.019100   -0.000637     0.047949   
    SELLERPLACE_AREA            -0.001079    0.001265    -0.003566   
    CNT_PAYMENT                 -0.002505    0.000025     0.521390   
    DAYS_FIRST_DRAWING          -0.042299   -0.001015     0.171550   
    DAYS_FIRST_DUE              -0.005496   -0.000662    -0.017413   
    DAYS_LAST_DUE_1ST_VERSION   -0.007966    0.000058    -0.014891   
    DAYS_LAST_DUE               -0.012561   -0.000443     0.108730   
    DAYS_TERMINATION            -0.013233   -0.000232     0.100696   
    NFLAG_INSURED_ON_APPROVAL    0.003986    0.000876     0.283082   
    
                               AMT_APPLICATION  AMT_CREDIT  AMT_DOWN_PAYMENT  \
    SK_ID_PREV                        0.003302    0.003659         -0.007224   
    SK_ID_CURR                        0.000280    0.000194         -0.000072   
    AMT_ANNUITY                       0.824023    0.832813          0.071283   
    AMT_APPLICATION                   1.000000    0.975824          0.058825   
    AMT_CREDIT                        0.975824    1.000000         -0.003159   
    AMT_DOWN_PAYMENT                  0.058825   -0.003159          1.000000   
    AMT_GOODS_PRICE                   0.999896    0.975880          0.058805   
    HOUR_APPR_PROCESS_START          -0.014415   -0.021038          0.042022   
    NFLAG_LAST_APPL_IN_DAY            0.004310   -0.025179          0.011681   
    RATE_DOWN_PAYMENT                -0.131729   -0.173069          0.514452   
    RATE_INTEREST_PRIMARY            -0.019967   -0.023197          0.021244   
    RATE_INTEREST_PRIVILEGED         -0.022603   -0.026072          0.022448   
    DAYS_DECISION                     0.133660    0.133763         -0.132960   
    SELLERPLACE_AREA                 -0.007649   -0.009567          0.012622   
    CNT_PAYMENT                       0.715265    0.712785         -0.004229   
    DAYS_FIRST_DRAWING                0.010710   -0.014490          0.125868   
    DAYS_FIRST_DUE                   -0.032446    0.001101         -0.027133   
    DAYS_LAST_DUE_1ST_VERSION        -0.054875    0.026384         -0.051848   
    DAYS_LAST_DUE                     0.102674    0.134694         -0.035666   
    DAYS_TERMINATION                  0.087556    0.127666         -0.037612   
    NFLAG_INSURED_ON_APPROVAL         0.259219    0.263932         -0.113568   
    
                               AMT_GOODS_PRICE  HOUR_APPR_PROCESS_START  \
    SK_ID_PREV                        0.003288                -0.002652   
    SK_ID_CURR                        0.000293                 0.002842   
    AMT_ANNUITY                       0.824079                -0.005264   
    AMT_APPLICATION                   0.999896                -0.014415   
    AMT_CREDIT                        0.975880                -0.021038   
    AMT_DOWN_PAYMENT                  0.058805                 0.042022   
    AMT_GOODS_PRICE                   1.000000                -0.014433   
    HOUR_APPR_PROCESS_START          -0.014433                 1.000000   
    NFLAG_LAST_APPL_IN_DAY            0.004042                 0.005789   
    RATE_DOWN_PAYMENT                -0.131753                 0.079911   
    RATE_INTEREST_PRIMARY            -0.019970                 0.027207   
    RATE_INTEREST_PRIVILEGED         -0.022606                 0.030166   
    DAYS_DECISION                     0.133687                -0.039962   
    SELLERPLACE_AREA                 -0.007652                 0.015671   
    CNT_PAYMENT                       0.715152                -0.019840   
    DAYS_FIRST_DRAWING                0.010624                 0.047607   
    DAYS_FIRST_DUE                   -0.032455                 0.003501   
    DAYS_LAST_DUE_1ST_VERSION        -0.054889                -0.003305   
    DAYS_LAST_DUE                     0.102639                 0.001274   
    DAYS_TERMINATION                  0.087521                 0.001747   
    NFLAG_INSURED_ON_APPROVAL         0.259219                -0.117318   
    
                               NFLAG_LAST_APPL_IN_DAY  RATE_DOWN_PAYMENT  ...  \
    SK_ID_PREV                              -0.002828          -0.015673  ...   
    SK_ID_CURR                               0.000098           0.000629  ...   
    AMT_ANNUITY                              0.004065          -0.092970  ...   
    AMT_APPLICATION                          0.004310          -0.131729  ...   
    AMT_CREDIT                              -0.025179          -0.173069  ...   
    AMT_DOWN_PAYMENT                         0.011681           0.514452  ...   
    AMT_GOODS_PRICE                          0.004042          -0.131753  ...   
    HOUR_APPR_PROCESS_START                  0.005789           0.079911  ...   
    NFLAG_LAST_APPL_IN_DAY                   1.000000           0.024515  ...   
    RATE_DOWN_PAYMENT                        0.024515           1.000000  ...   
    RATE_INTEREST_PRIMARY                    0.002995           0.065939  ...   
    RATE_INTEREST_PRIVILEGED                 0.003253           0.074099  ...   
    DAYS_DECISION                            0.016555          -0.375376  ...   
    SELLERPLACE_AREA                         0.000912           0.013461  ...   
    CNT_PAYMENT                              0.041536          -0.097750  ...   
    DAYS_FIRST_DRAWING                       0.053516           0.299580  ...   
    DAYS_FIRST_DUE                           0.006173          -0.059602  ...   
    DAYS_LAST_DUE_1ST_VERSION                0.010711          -0.108930  ...   
    DAYS_LAST_DUE                            0.017132          -0.108707  ...   
    DAYS_TERMINATION                         0.018365          -0.111943  ...   
    NFLAG_INSURED_ON_APPROVAL               -0.007124          -0.183400  ...   
    
                               RATE_INTEREST_PRIVILEGED  DAYS_DECISION  \
    SK_ID_PREV                                -0.003802       0.019100   
    SK_ID_CURR                                 0.001177      -0.000637   
    AMT_ANNUITY                               -0.027416       0.047949   
    AMT_APPLICATION                           -0.022603       0.133660   
    AMT_CREDIT                                -0.026072       0.133763   
    AMT_DOWN_PAYMENT                           0.022448      -0.132960   
    AMT_GOODS_PRICE                           -0.022606       0.133687   
    HOUR_APPR_PROCESS_START                    0.030166      -0.039962   
    NFLAG_LAST_APPL_IN_DAY                     0.003253       0.016555   
    RATE_DOWN_PAYMENT                          0.074099      -0.375376   
    RATE_INTEREST_PRIMARY                      0.898587       0.038588   
    RATE_INTEREST_PRIVILEGED                   1.000000       0.043345   
    DAYS_DECISION                              0.043345       1.000000   
    SELLERPLACE_AREA                          -0.002148      -0.018382   
    CNT_PAYMENT                               -0.001614       0.018016   
    DAYS_FIRST_DRAWING                         0.045368      -0.343115   
    DAYS_FIRST_DUE                             0.012940       0.093952   
    DAYS_LAST_DUE_1ST_VERSION                 -0.013738      -0.003348   
    DAYS_LAST_DUE                              0.025629       0.222420   
    DAYS_TERMINATION                           0.025560       0.180307   
    NFLAG_INSURED_ON_APPROVAL                 -0.051766      -0.028905   
    
                               SELLERPLACE_AREA  CNT_PAYMENT  DAYS_FIRST_DRAWING  \
    SK_ID_PREV                        -0.001079    -0.002505           -0.042299   
    SK_ID_CURR                         0.001265     0.000025           -0.001015   
    AMT_ANNUITY                       -0.003566     0.521390            0.171550   
    AMT_APPLICATION                   -0.007649     0.715265            0.010710   
    AMT_CREDIT                        -0.009567     0.712785           -0.014490   
    AMT_DOWN_PAYMENT                   0.012622    -0.004229            0.125868   
    AMT_GOODS_PRICE                   -0.007652     0.715152            0.010624   
    HOUR_APPR_PROCESS_START            0.015671    -0.019840            0.047607   
    NFLAG_LAST_APPL_IN_DAY             0.000912     0.041536            0.053516   
    RATE_DOWN_PAYMENT                  0.013461    -0.097750            0.299580   
    RATE_INTEREST_PRIMARY             -0.001668    -0.001481            0.041995   
    RATE_INTEREST_PRIVILEGED          -0.002148    -0.001614            0.045368   
    DAYS_DECISION                     -0.018382     0.018016           -0.343115   
    SELLERPLACE_AREA                   1.000000     0.000540            0.023655   
    CNT_PAYMENT                        0.000540     1.000000            0.173422   
    DAYS_FIRST_DRAWING                 0.023655     0.173422            1.000000   
    DAYS_FIRST_DUE                     0.000570    -0.111871            0.113083   
    DAYS_LAST_DUE_1ST_VERSION         -0.002900    -0.208093           -0.116390   
    DAYS_LAST_DUE                      0.001006     0.085778            0.193188   
    DAYS_TERMINATION                   0.000952     0.067260            0.155392   
    NFLAG_INSURED_ON_APPROVAL         -0.018280     0.320520            0.177652   
    
                               DAYS_FIRST_DUE  DAYS_LAST_DUE_1ST_VERSION  \
    SK_ID_PREV                      -0.005496                  -0.007966   
    SK_ID_CURR                      -0.000662                   0.000058   
    AMT_ANNUITY                     -0.017413                  -0.014891   
    AMT_APPLICATION                 -0.032446                  -0.054875   
    AMT_CREDIT                       0.001101                   0.026384   
    AMT_DOWN_PAYMENT                -0.027133                  -0.051848   
    AMT_GOODS_PRICE                 -0.032455                  -0.054889   
    HOUR_APPR_PROCESS_START          0.003501                  -0.003305   
    NFLAG_LAST_APPL_IN_DAY           0.006173                   0.010711   
    RATE_DOWN_PAYMENT               -0.059602                  -0.108930   
    RATE_INTEREST_PRIMARY            0.009844                  -0.012593   
    RATE_INTEREST_PRIVILEGED         0.012940                  -0.013738   
    DAYS_DECISION                    0.093952                  -0.003348   
    SELLERPLACE_AREA                 0.000570                  -0.002900   
    CNT_PAYMENT                     -0.111871                  -0.208093   
    DAYS_FIRST_DRAWING               0.113083                  -0.116390   
    DAYS_FIRST_DUE                   1.000000                   0.523908   
    DAYS_LAST_DUE_1ST_VERSION        0.523908                   1.000000   
    DAYS_LAST_DUE                    0.416564                   0.455646   
    DAYS_TERMINATION                 0.342871                   0.521104   
    NFLAG_INSURED_ON_APPROVAL       -0.119048                  -0.221947   
    
                               DAYS_LAST_DUE  DAYS_TERMINATION  \
    SK_ID_PREV                     -0.012561         -0.013233   
    SK_ID_CURR                     -0.000443         -0.000232   
    AMT_ANNUITY                     0.108730          0.100696   
    AMT_APPLICATION                 0.102674          0.087556   
    AMT_CREDIT                      0.134694          0.127666   
    AMT_DOWN_PAYMENT               -0.035666         -0.037612   
    AMT_GOODS_PRICE                 0.102639          0.087521   
    HOUR_APPR_PROCESS_START         0.001274          0.001747   
    NFLAG_LAST_APPL_IN_DAY          0.017132          0.018365   
    RATE_DOWN_PAYMENT              -0.108707         -0.111943   
    RATE_INTEREST_PRIMARY           0.020100          0.020021   
    RATE_INTEREST_PRIVILEGED        0.025629          0.025560   
    DAYS_DECISION                   0.222420          0.180307   
    SELLERPLACE_AREA                0.001006          0.000952   
    CNT_PAYMENT                     0.085778          0.067260   
    DAYS_FIRST_DRAWING              0.193188          0.155392   
    DAYS_FIRST_DUE                  0.416564          0.342871   
    DAYS_LAST_DUE_1ST_VERSION       0.455646          0.521104   
    DAYS_LAST_DUE                   1.000000          0.935062   
    DAYS_TERMINATION                0.935062          1.000000   
    NFLAG_INSURED_ON_APPROVAL       0.012560         -0.003065   
    
                               NFLAG_INSURED_ON_APPROVAL  
    SK_ID_PREV                                  0.003986  
    SK_ID_CURR                                  0.000876  
    AMT_ANNUITY                                 0.283082  
    AMT_APPLICATION                             0.259219  
    AMT_CREDIT                                  0.263932  
    AMT_DOWN_PAYMENT                           -0.113568  
    AMT_GOODS_PRICE                             0.259219  
    HOUR_APPR_PROCESS_START                    -0.117318  
    NFLAG_LAST_APPL_IN_DAY                     -0.007124  
    RATE_DOWN_PAYMENT                          -0.183400  
    RATE_INTEREST_PRIMARY                      -0.045485  
    RATE_INTEREST_PRIVILEGED                   -0.051766  
    DAYS_DECISION                              -0.028905  
    SELLERPLACE_AREA                           -0.018280  
    CNT_PAYMENT                                 0.320520  
    DAYS_FIRST_DRAWING                          0.177652  
    DAYS_FIRST_DUE                             -0.119048  
    DAYS_LAST_DUE_1ST_VERSION                  -0.221947  
    DAYS_LAST_DUE                               0.012560  
    DAYS_TERMINATION                           -0.003065  
    NFLAG_INSURED_ON_APPROVAL                   1.000000  
    
    [21 rows x 21 columns]


.. code:: ipython3

    # Visualize the correlation matrix using a heatmap.

.. code:: ipython3

    # Correlation matrix: the matrix of correlations between numeric variables.

.. code:: ipython3

    # annot=True: shows the correlation values in each cell of the heatmap.

.. code:: ipython3

    #cmap='coolwarm': color scheme for the heatmap.

.. code:: ipython3

    plt.figure(figsize=(12, 8))
    sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', annot_kws={'size':8}, fmt='.2f')
    plt.xticks(rotation=45, ha='right', fontsize=10)
    plt.yticks(fontsize=10)
    plt.title('Corrleation Matrix of Numerical Variables', fontsize=14)
    plt.show()



.. image:: output_10_0.png


.. code:: ipython3

    # Loading the application_data CSV file and the previous_application CSV file.

.. code:: ipython3

    df_previous = pd.read_csv('/Users/nilla/Downloads/previous_application.csv')
    df = pd.read_csv('/Users/nilla/Downloads/application_data.csv')

.. code:: ipython3

    # Group by contract status and compute the average credit amount.

.. code:: ipython3

    avg_credit_by_status = df_previous.groupby('NAME_CONTRACT_STATUS')['AMT_CREDIT'].mean()

.. code:: ipython3

    # Display the average credit amount by contract status.

.. code:: ipython3

    print(avg_credit_by_status)


.. parsed-literal::

    NAME_CONTRACT_STATUS
    Approved        202564.182131
    Canceled         24187.057127
    Refused         371689.841222
    Unused offer     69783.990800
    Name: AMT_CREDIT, dtype: float64


.. code:: ipython3

    # Create a bar plot of average credit amount by contract status.

.. code:: ipython3

    avg_credit_by_status.plot(kind='bar')
    plt.title('Average Credit Amount by Contract Status')
    plt.xlabel('Contract Status')
    plt.ylabel('Average Credit Amount')
    plt.xticks(rotation=0)
    plt.show()



.. image:: output_18_0.png


.. code:: ipython3

    # Box plot to show the distribution of credit amount by loan purpose.

.. code:: ipython3

    plt.figure(figsize=(12, 6))
    sns.boxplot(x='NAME_CASH_LOAN_PURPOSE', y='AMT_CREDIT', data=df_previous)
    plt.title('Credit Amount Distribution by Loan Purpose')
    plt.xlabel('Loan Purpose')
    plt.ylabel('Credit Amount')
    plt.xticks(rotation=90)
    plt.show()



.. image:: output_20_0.png


.. code:: ipython3

    # Merge df_previous with the TARGET column from df based on a 

.. code:: ipython3

    df_previous = df_previous.merge(df[['SK_ID_CURR', 'TARGET']], on='SK_ID_CURR', how='left')

.. code:: ipython3

    # Plot distribution of credit amount for defaulted and non-defaulted loans.

.. code:: ipython3

    plt.figure(figsize=(10, 6))
    sns.histplot(df_previous[df_previous['TARGET'] == 1]['AMT_CREDIT'], color='red', label='Defaulted', kde=True)
    sns.histplot(df_previous[df_previous['TARGET'] == 0]['AMT_CREDIT'], color='blue', label='Not Defaulted', kde=True)
    plt.title('Credit Amount Distribution for Defaulted vs. Non-Defaulted Loans')
    plt.xlabel('Credit Amount')
    plt.ylabel('Frequency')
    plt.legend()
    plt.show()



.. image:: output_24_0.png


.. code:: ipython3

    # List of categorical columns to encode.

.. code:: ipython3

    categorical_columns = ['NAME_CONTRACT_STATUS', 'NAME_CASH_LOAN_PURPOSE']

.. code:: ipython3

    # Encoding categorical variables (e.g., contract status and loan purpose) using one-hot encoding.

.. code:: ipython3

    df_previous = pd.get_dummies(df_previous, columns=['NAME_CONTRACT_STATUS', 'NAME_CASH_LOAN_PURPOSE'], drop_first=True)

.. code:: ipython3

    # Prepare features and Target for the Model.

.. code:: ipython3

    from sklearn.model_selection import train_test_split
    from sklearn.linear_model import LogisticRegression
    from sklearn.metrics import classification_report, confusion_matrix

.. code:: ipython3

    # Define features and taregt variable for logistic regression.

.. code:: ipython3

    # Assuming 'TARGET' is the default risk indicator.

.. code:: ipython3

    features = ['AMT_CREDIT', 'AMT_ANNUITY'] + [col for col in df_previous.columns if 'NAME_CONTRACT_STATUS' in col 
                                                or 'NAME_CASH_LOAN_PURPOSE' in col]
    X = df_previous[features]
    y = df_previous['TARGET']

.. code:: ipython3

    # Split the data into training and testing sets.

.. code:: ipython3

    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

.. code:: ipython3

    # Plot histograms of numerical features.

.. code:: ipython3

    for col in X_train.columns:
        plt.figure(figsize=(8, 4))
        sns.histplot(X_train[col], kde=True)
        plt.title(f'Distribution of {col}')
        plt.show()



.. image:: output_37_0.png



.. image:: output_37_1.png



.. image:: output_37_2.png



.. image:: output_37_3.png



.. image:: output_37_4.png



.. image:: output_37_5.png



.. image:: output_37_6.png



.. image:: output_37_7.png



.. image:: output_37_8.png



.. image:: output_37_9.png



.. image:: output_37_10.png



.. image:: output_37_11.png



.. image:: output_37_12.png



.. image:: output_37_13.png



.. image:: output_37_14.png



.. image:: output_37_15.png



.. image:: output_37_16.png



.. image:: output_37_17.png



.. image:: output_37_18.png



.. image:: output_37_19.png



.. image:: output_37_20.png



.. image:: output_37_21.png



.. image:: output_37_22.png



.. image:: output_37_23.png



.. image:: output_37_24.png



.. image:: output_37_25.png



.. image:: output_37_26.png



.. image:: output_37_27.png



.. image:: output_37_28.png


.. code:: ipython3

    # Calculating skewness numerically.

.. code:: ipython3

    skew_values= X_train.skew()
    print(skew_values)


.. parsed-literal::

    AMT_CREDIT                                                   3.236333
    AMT_ANNUITY                                                  2.701575
    NAME_CONTRACT_STATUS_Canceled                                1.586700
    NAME_CONTRACT_STATUS_Refused                                 1.717790
    NAME_CONTRACT_STATUS_Unused offer                            7.742186
    NAME_CASH_LOAN_PURPOSE_Business development                 64.827332
    NAME_CASH_LOAN_PURPOSE_Buying a garage                     106.526947
    NAME_CASH_LOAN_PURPOSE_Buying a holiday home / land         56.725697
    NAME_CASH_LOAN_PURPOSE_Buying a home                        43.889569
    NAME_CASH_LOAN_PURPOSE_Buying a new car                     40.657389
    NAME_CASH_LOAN_PURPOSE_Buying a used car                    23.965824
    NAME_CASH_LOAN_PURPOSE_Car repairs                          45.216724
    NAME_CASH_LOAN_PURPOSE_Education                            32.306196
    NAME_CASH_LOAN_PURPOSE_Everyday expenses                    26.418400
    NAME_CASH_LOAN_PURPOSE_Furniture                            46.847141
    NAME_CASH_LOAN_PURPOSE_Gasification / water supply          73.721886
    NAME_CASH_LOAN_PURPOSE_Hobby                               170.955550
    NAME_CASH_LOAN_PURPOSE_Journey                              36.617668
    NAME_CASH_LOAN_PURPOSE_Medicine                             27.607121
    NAME_CASH_LOAN_PURPOSE_Money for a third person            262.241581
    NAME_CASH_LOAN_PURPOSE_Other                                10.168698
    NAME_CASH_LOAN_PURPOSE_Payments on other loans              29.355724
    NAME_CASH_LOAN_PURPOSE_Purchase of electronic equipment     39.391929
    NAME_CASH_LOAN_PURPOSE_Refusal to name the goal            341.924261
    NAME_CASH_LOAN_PURPOSE_Repairs                               8.230120
    NAME_CASH_LOAN_PURPOSE_Urgent needs                         14.034337
    NAME_CASH_LOAN_PURPOSE_Wedding / gift / holiday             41.246864
    NAME_CASH_LOAN_PURPOSE_XAP                                  -0.210730
    NAME_CASH_LOAN_PURPOSE_XNA                                   0.383074
    dtype: float64


.. code:: ipython3

    # The data appears to be right-skewed (also known as positively skewed), based on these observations I chose to fill

.. code:: ipython3

    # the missing values using the Median since it's less influenced by outliers unlike the mean.

.. code:: ipython3

    # Select only numeric columns in X_train and X_test.

.. code:: ipython3

    numeric_cols = X_train.select_dtypes(include=['number']).columns

.. code:: ipython3

    # Fill missing values with the median for each column.

.. code:: ipython3

    for col in numeric_cols:
        X_train[col] = X_train[col].fillna(X_train[col].median())
        X_test[col] = X_test[col].fillna(X_test[col].median())

.. code:: ipython3

    # Drop the target column from X and keep only rows with non-NaN TARGET values.

.. code:: ipython3

    # Remove rows with NaN in TARGET. Use all columns except 'TARGET' for X. Use 'TARGET' column for y.

.. code:: ipython3

    df = df.dropna(subset=['TARGET'])
    X = df.drop(columns=['TARGET'])
    y = df['TARGET']

.. code:: ipython3

    # Checking shape to confirm they match.

.. code:: ipython3

    print('Shape of X:', X.shape)
    print('Shape of y:', y.shape)


.. parsed-literal::

    Shape of X: (307511, 121)
    Shape of y: (307511,)


.. code:: ipython3

    # Split the data into training and testing sets.

.. code:: ipython3

    from sklearn.model_selection import train_test_split
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

.. code:: ipython3

    # Select only numeric columns for model training.

.. code:: ipython3

    X_train_numeric = X_train.select_dtypes(include=['number'])
    X_test_numeric = X_test.select_dtypes(include=['number'])

.. code:: ipython3

    # Fill NaN values in numeric columns with the median.

.. code:: ipython3

    X_train_numeric = X_train_numeric.fillna(X_train_numeric.median())
    X_test_numeric = X_test_numeric.fillna(X_test_numeric.median())

.. code:: ipython3

    # Update X_train and X_test with only numeric data.

.. code:: ipython3

    X_train[X_train_numeric.columns] = X_train_numeric
    X_test[X_test_numeric.columns] = X_test_numeric

.. code:: ipython3

    print('NaN values in X_train:', X_train.isna().sum().sum())
    print('NaN values in y_train:', y_train.isna().sum().sum())


.. parsed-literal::

    NaN values in X_train: 535083
    NaN values in y_train: 0


.. code:: ipython3

    print(X_train.dtypes)


.. parsed-literal::

    SK_ID_CURR                      int64
    NAME_CONTRACT_TYPE             object
    CODE_GENDER                    object
    FLAG_OWN_CAR                   object
    FLAG_OWN_REALTY                object
                                   ...   
    AMT_REQ_CREDIT_BUREAU_DAY     float64
    AMT_REQ_CREDIT_BUREAU_WEEK    float64
    AMT_REQ_CREDIT_BUREAU_MON     float64
    AMT_REQ_CREDIT_BUREAU_QRT     float64
    AMT_REQ_CREDIT_BUREAU_YEAR    float64
    Length: 121, dtype: object


.. code:: ipython3

    # Identify categorical columns in X_train.

.. code:: ipython3

    categorical_columns = X_train.select_dtypes(include=['object']).columns
    print('Categorical columns in X_train:', categorical_columns)


.. parsed-literal::

    Categorical columns in X_train: Index([], dtype='object')


.. code:: ipython3

    # Identify common categorical columns between X_train and X_test.

.. code:: ipython3

    common_categorical_columns = [col for col in categorical_columns if col in X_test.columns]
    print('Common categorical columns in both X-train and X_test:', common_categorical_columns)


.. parsed-literal::

    Common categorical columns in both X-train and X_test: []


.. code:: ipython3

    # Apply one-hot encoding to categorical columns in both X_train and X_test.

.. code:: ipython3

    X_train = pd.get_dummies(X_train, drop_first=True)
    X_test = pd.get_dummies(X_test, drop_first=True)

.. code:: ipython3

    # Align X_train and X_test after encoding.

.. code:: ipython3

    X_train, X_test = X_train.align(X_test, join='left', axis=1, fill_value=0)

.. code:: ipython3

    # Initialize and fit the logistic regression model.

.. code:: ipython3

    #from sklearn.linear_model import LogisticRegression
    from sklearn.metrics import classification_report, confusion_matrix
    
    model = LogisticRegression(max_iter=1000, solver='liblinear')
    model.fit(X_train, y_train)




.. raw:: html

    <style>#sk-container-id-1 {
      /* Definition of color scheme common for light and dark mode */
      --sklearn-color-text: black;
      --sklearn-color-line: gray;
      /* Definition of color scheme for unfitted estimators */
      --sklearn-color-unfitted-level-0: #fff5e6;
      --sklearn-color-unfitted-level-1: #f6e4d2;
      --sklearn-color-unfitted-level-2: #ffe0b3;
      --sklearn-color-unfitted-level-3: chocolate;
      /* Definition of color scheme for fitted estimators */
      --sklearn-color-fitted-level-0: #f0f8ff;
      --sklearn-color-fitted-level-1: #d4ebff;
      --sklearn-color-fitted-level-2: #b3dbfd;
      --sklearn-color-fitted-level-3: cornflowerblue;
    
      /* Specific color for light theme */
      --sklearn-color-text-on-default-background: var(--sg-text-color, var(--theme-code-foreground, var(--jp-content-font-color1, black)));
      --sklearn-color-background: var(--sg-background-color, var(--theme-background, var(--jp-layout-color0, white)));
      --sklearn-color-border-box: var(--sg-text-color, var(--theme-code-foreground, var(--jp-content-font-color1, black)));
      --sklearn-color-icon: #696969;
    
      @media (prefers-color-scheme: dark) {
        /* Redefinition of color scheme for dark theme */
        --sklearn-color-text-on-default-background: var(--sg-text-color, var(--theme-code-foreground, var(--jp-content-font-color1, white)));
        --sklearn-color-background: var(--sg-background-color, var(--theme-background, var(--jp-layout-color0, #111)));
        --sklearn-color-border-box: var(--sg-text-color, var(--theme-code-foreground, var(--jp-content-font-color1, white)));
        --sklearn-color-icon: #878787;
      }
    }
    
    #sk-container-id-1 {
      color: var(--sklearn-color-text);
    }
    
    #sk-container-id-1 pre {
      padding: 0;
    }
    
    #sk-container-id-1 input.sk-hidden--visually {
      border: 0;
      clip: rect(1px 1px 1px 1px);
      clip: rect(1px, 1px, 1px, 1px);
      height: 1px;
      margin: -1px;
      overflow: hidden;
      padding: 0;
      position: absolute;
      width: 1px;
    }
    
    #sk-container-id-1 div.sk-dashed-wrapped {
      border: 1px dashed var(--sklearn-color-line);
      margin: 0 0.4em 0.5em 0.4em;
      box-sizing: border-box;
      padding-bottom: 0.4em;
      background-color: var(--sklearn-color-background);
    }
    
    #sk-container-id-1 div.sk-container {
      /* jupyter's `normalize.less` sets `[hidden] { display: none; }`
         but bootstrap.min.css set `[hidden] { display: none !important; }`
         so we also need the `!important` here to be able to override the
         default hidden behavior on the sphinx rendered scikit-learn.org.
         See: https://github.com/scikit-learn/scikit-learn/issues/21755 */
      display: inline-block !important;
      position: relative;
    }
    
    #sk-container-id-1 div.sk-text-repr-fallback {
      display: none;
    }
    
    div.sk-parallel-item,
    div.sk-serial,
    div.sk-item {
      /* draw centered vertical line to link estimators */
      background-image: linear-gradient(var(--sklearn-color-text-on-default-background), var(--sklearn-color-text-on-default-background));
      background-size: 2px 100%;
      background-repeat: no-repeat;
      background-position: center center;
    }
    
    /* Parallel-specific style estimator block */
    
    #sk-container-id-1 div.sk-parallel-item::after {
      content: "";
      width: 100%;
      border-bottom: 2px solid var(--sklearn-color-text-on-default-background);
      flex-grow: 1;
    }
    
    #sk-container-id-1 div.sk-parallel {
      display: flex;
      align-items: stretch;
      justify-content: center;
      background-color: var(--sklearn-color-background);
      position: relative;
    }
    
    #sk-container-id-1 div.sk-parallel-item {
      display: flex;
      flex-direction: column;
    }
    
    #sk-container-id-1 div.sk-parallel-item:first-child::after {
      align-self: flex-end;
      width: 50%;
    }
    
    #sk-container-id-1 div.sk-parallel-item:last-child::after {
      align-self: flex-start;
      width: 50%;
    }
    
    #sk-container-id-1 div.sk-parallel-item:only-child::after {
      width: 0;
    }
    
    /* Serial-specific style estimator block */
    
    #sk-container-id-1 div.sk-serial {
      display: flex;
      flex-direction: column;
      align-items: center;
      background-color: var(--sklearn-color-background);
      padding-right: 1em;
      padding-left: 1em;
    }
    
    
    /* Toggleable style: style used for estimator/Pipeline/ColumnTransformer box that is
    clickable and can be expanded/collapsed.
    - Pipeline and ColumnTransformer use this feature and define the default style
    - Estimators will overwrite some part of the style using the `sk-estimator` class
    */
    
    /* Pipeline and ColumnTransformer style (default) */
    
    #sk-container-id-1 div.sk-toggleable {
      /* Default theme specific background. It is overwritten whether we have a
      specific estimator or a Pipeline/ColumnTransformer */
      background-color: var(--sklearn-color-background);
    }
    
    /* Toggleable label */
    #sk-container-id-1 label.sk-toggleable__label {
      cursor: pointer;
      display: block;
      width: 100%;
      margin-bottom: 0;
      padding: 0.5em;
      box-sizing: border-box;
      text-align: center;
    }
    
    #sk-container-id-1 label.sk-toggleable__label-arrow:before {
      /* Arrow on the left of the label */
      content: "▸";
      float: left;
      margin-right: 0.25em;
      color: var(--sklearn-color-icon);
    }
    
    #sk-container-id-1 label.sk-toggleable__label-arrow:hover:before {
      color: var(--sklearn-color-text);
    }
    
    /* Toggleable content - dropdown */
    
    #sk-container-id-1 div.sk-toggleable__content {
      max-height: 0;
      max-width: 0;
      overflow: hidden;
      text-align: left;
      /* unfitted */
      background-color: var(--sklearn-color-unfitted-level-0);
    }
    
    #sk-container-id-1 div.sk-toggleable__content.fitted {
      /* fitted */
      background-color: var(--sklearn-color-fitted-level-0);
    }
    
    #sk-container-id-1 div.sk-toggleable__content pre {
      margin: 0.2em;
      border-radius: 0.25em;
      color: var(--sklearn-color-text);
      /* unfitted */
      background-color: var(--sklearn-color-unfitted-level-0);
    }
    
    #sk-container-id-1 div.sk-toggleable__content.fitted pre {
      /* unfitted */
      background-color: var(--sklearn-color-fitted-level-0);
    }
    
    #sk-container-id-1 input.sk-toggleable__control:checked~div.sk-toggleable__content {
      /* Expand drop-down */
      max-height: 200px;
      max-width: 100%;
      overflow: auto;
    }
    
    #sk-container-id-1 input.sk-toggleable__control:checked~label.sk-toggleable__label-arrow:before {
      content: "▾";
    }
    
    /* Pipeline/ColumnTransformer-specific style */
    
    #sk-container-id-1 div.sk-label input.sk-toggleable__control:checked~label.sk-toggleable__label {
      color: var(--sklearn-color-text);
      background-color: var(--sklearn-color-unfitted-level-2);
    }
    
    #sk-container-id-1 div.sk-label.fitted input.sk-toggleable__control:checked~label.sk-toggleable__label {
      background-color: var(--sklearn-color-fitted-level-2);
    }
    
    /* Estimator-specific style */
    
    /* Colorize estimator box */
    #sk-container-id-1 div.sk-estimator input.sk-toggleable__control:checked~label.sk-toggleable__label {
      /* unfitted */
      background-color: var(--sklearn-color-unfitted-level-2);
    }
    
    #sk-container-id-1 div.sk-estimator.fitted input.sk-toggleable__control:checked~label.sk-toggleable__label {
      /* fitted */
      background-color: var(--sklearn-color-fitted-level-2);
    }
    
    #sk-container-id-1 div.sk-label label.sk-toggleable__label,
    #sk-container-id-1 div.sk-label label {
      /* The background is the default theme color */
      color: var(--sklearn-color-text-on-default-background);
    }
    
    /* On hover, darken the color of the background */
    #sk-container-id-1 div.sk-label:hover label.sk-toggleable__label {
      color: var(--sklearn-color-text);
      background-color: var(--sklearn-color-unfitted-level-2);
    }
    
    /* Label box, darken color on hover, fitted */
    #sk-container-id-1 div.sk-label.fitted:hover label.sk-toggleable__label.fitted {
      color: var(--sklearn-color-text);
      background-color: var(--sklearn-color-fitted-level-2);
    }
    
    /* Estimator label */
    
    #sk-container-id-1 div.sk-label label {
      font-family: monospace;
      font-weight: bold;
      display: inline-block;
      line-height: 1.2em;
    }
    
    #sk-container-id-1 div.sk-label-container {
      text-align: center;
    }
    
    /* Estimator-specific */
    #sk-container-id-1 div.sk-estimator {
      font-family: monospace;
      border: 1px dotted var(--sklearn-color-border-box);
      border-radius: 0.25em;
      box-sizing: border-box;
      margin-bottom: 0.5em;
      /* unfitted */
      background-color: var(--sklearn-color-unfitted-level-0);
    }
    
    #sk-container-id-1 div.sk-estimator.fitted {
      /* fitted */
      background-color: var(--sklearn-color-fitted-level-0);
    }
    
    /* on hover */
    #sk-container-id-1 div.sk-estimator:hover {
      /* unfitted */
      background-color: var(--sklearn-color-unfitted-level-2);
    }
    
    #sk-container-id-1 div.sk-estimator.fitted:hover {
      /* fitted */
      background-color: var(--sklearn-color-fitted-level-2);
    }
    
    /* Specification for estimator info (e.g. "i" and "?") */
    
    /* Common style for "i" and "?" */
    
    .sk-estimator-doc-link,
    a:link.sk-estimator-doc-link,
    a:visited.sk-estimator-doc-link {
      float: right;
      font-size: smaller;
      line-height: 1em;
      font-family: monospace;
      background-color: var(--sklearn-color-background);
      border-radius: 1em;
      height: 1em;
      width: 1em;
      text-decoration: none !important;
      margin-left: 1ex;
      /* unfitted */
      border: var(--sklearn-color-unfitted-level-1) 1pt solid;
      color: var(--sklearn-color-unfitted-level-1);
    }
    
    .sk-estimator-doc-link.fitted,
    a:link.sk-estimator-doc-link.fitted,
    a:visited.sk-estimator-doc-link.fitted {
      /* fitted */
      border: var(--sklearn-color-fitted-level-1) 1pt solid;
      color: var(--sklearn-color-fitted-level-1);
    }
    
    /* On hover */
    div.sk-estimator:hover .sk-estimator-doc-link:hover,
    .sk-estimator-doc-link:hover,
    div.sk-label-container:hover .sk-estimator-doc-link:hover,
    .sk-estimator-doc-link:hover {
      /* unfitted */
      background-color: var(--sklearn-color-unfitted-level-3);
      color: var(--sklearn-color-background);
      text-decoration: none;
    }
    
    div.sk-estimator.fitted:hover .sk-estimator-doc-link.fitted:hover,
    .sk-estimator-doc-link.fitted:hover,
    div.sk-label-container:hover .sk-estimator-doc-link.fitted:hover,
    .sk-estimator-doc-link.fitted:hover {
      /* fitted */
      background-color: var(--sklearn-color-fitted-level-3);
      color: var(--sklearn-color-background);
      text-decoration: none;
    }
    
    /* Span, style for the box shown on hovering the info icon */
    .sk-estimator-doc-link span {
      display: none;
      z-index: 9999;
      position: relative;
      font-weight: normal;
      right: .2ex;
      padding: .5ex;
      margin: .5ex;
      width: min-content;
      min-width: 20ex;
      max-width: 50ex;
      color: var(--sklearn-color-text);
      box-shadow: 2pt 2pt 4pt #999;
      /* unfitted */
      background: var(--sklearn-color-unfitted-level-0);
      border: .5pt solid var(--sklearn-color-unfitted-level-3);
    }
    
    .sk-estimator-doc-link.fitted span {
      /* fitted */
      background: var(--sklearn-color-fitted-level-0);
      border: var(--sklearn-color-fitted-level-3);
    }
    
    .sk-estimator-doc-link:hover span {
      display: block;
    }
    
    /* "?"-specific style due to the `<a>` HTML tag */
    
    #sk-container-id-1 a.estimator_doc_link {
      float: right;
      font-size: 1rem;
      line-height: 1em;
      font-family: monospace;
      background-color: var(--sklearn-color-background);
      border-radius: 1rem;
      height: 1rem;
      width: 1rem;
      text-decoration: none;
      /* unfitted */
      color: var(--sklearn-color-unfitted-level-1);
      border: var(--sklearn-color-unfitted-level-1) 1pt solid;
    }
    
    #sk-container-id-1 a.estimator_doc_link.fitted {
      /* fitted */
      border: var(--sklearn-color-fitted-level-1) 1pt solid;
      color: var(--sklearn-color-fitted-level-1);
    }
    
    /* On hover */
    #sk-container-id-1 a.estimator_doc_link:hover {
      /* unfitted */
      background-color: var(--sklearn-color-unfitted-level-3);
      color: var(--sklearn-color-background);
      text-decoration: none;
    }
    
    #sk-container-id-1 a.estimator_doc_link.fitted:hover {
      /* fitted */
      background-color: var(--sklearn-color-fitted-level-3);
    }
    </style><div id="sk-container-id-1" class="sk-top-container"><div class="sk-text-repr-fallback"><pre>LogisticRegression(max_iter=1000, solver=&#x27;liblinear&#x27;)</pre><b>In a Jupyter environment, please rerun this cell to show the HTML representation or trust the notebook. <br />On GitHub, the HTML representation is unable to render, please try loading this page with nbviewer.org.</b></div><div class="sk-container" hidden><div class="sk-item"><div class="sk-estimator fitted sk-toggleable"><input class="sk-toggleable__control sk-hidden--visually" id="sk-estimator-id-1" type="checkbox" checked><label for="sk-estimator-id-1" class="sk-toggleable__label fitted sk-toggleable__label-arrow fitted">&nbsp;&nbsp;LogisticRegression<a class="sk-estimator-doc-link fitted" rel="noreferrer" target="_blank" href="https://scikit-learn.org/1.4/modules/generated/sklearn.linear_model.LogisticRegression.html">?<span>Documentation for LogisticRegression</span></a><span class="sk-estimator-doc-link fitted">i<span>Fitted</span></span></label><div class="sk-toggleable__content fitted"><pre>LogisticRegression(max_iter=1000, solver=&#x27;liblinear&#x27;)</pre></div> </div></div></div></div>



.. code:: ipython3

    # Make predictions and evaluate the model.

.. code:: ipython3

    # Print classification report and confusion matrix.

.. code:: ipython3

    y_pred = model.predict(X_test)
    print('Classification Report:\n', classification_report(y_test, y_pred))
    print('Confusion Matrix:\n', confusion_matrix(y_test, y_pred))


.. parsed-literal::

    Classification Report:
                   precision    recall  f1-score   support
    
               0       0.92      1.00      0.96     84841
               1       0.00      0.00      0.00      7413
    
        accuracy                           0.92     92254
       macro avg       0.46      0.50      0.48     92254
    weighted avg       0.85      0.92      0.88     92254
    
    Confusion Matrix:
     [[84840     1]
     [ 7413     0]]


.. code:: ipython3

    # Check feature importance by examining the coefficients in logistic regression.

.. code:: ipython3

    if len(model.coef_[0]) == len(X_train.columns):
        coefficients = pd.Series(model.coef_[0], index=X_train.columns)
        # Sort by absolute value and select the top 10
        top_features = coefficients.abs().sort_values(ascending=False).head(10)
        top_features.plot(kind='bar')
        plt.title('Top 10 Features Importance in Predicting Loan Default')
        plt.xlabel('Feature')
        plt.ylabel('Coefficient Value')
        plt.xticks(rotation=60)
        plt.show()
    else:
        print('Mismatch between number of coefficients and features.')



.. image:: output_75_0.png


.. code:: ipython3

    import joblib
    joblib.dump(model, 'logistic_regression_model.pkl')




.. parsed-literal::

    ['logistic_regression_model.pkl']



.. code:: ipython3

    import os
    print(os.listdir())


.. parsed-literal::

    ['.zshrc.save', 'Untitled7.ipynb', '.config', 'Music', '.condarc', 'Untitled5.ipynb', 'Untitled1.ipynb', '.DS_Store', '.CFUserTextEncoding', 'logistic_regression_model.pkl', '.xonshrc', 'Untitled3.ipynb', 'Untitled.ipynb', '.zshrc', 'Untitled4.ipynb', 'Untitled6.ipynb', 'Pictures', 'Untitled2.ipynb', '.ipython', 'Desktop', 'Library', '.matplotlib', '.bash_profile.pysave', '.cups', '.bash_sessions', 'Public', '.idlerc', '.tcshrc', '.anaconda', 'Untitled8.ipynb', 'Movies', 'Applications', '.Trash', '.ipynb_checkpoints', 'df_previous_cleaned.csv', '.jupyter', 'Documents', '.bash_profile', 'Downloads', '.continuum', '.bash_history', '.conda']


