  CREATE OR REPLACE FORCE EDITIONABLE VIEW "NGCANIBPSDEV"."VIW_DOCGEN_VL_REVIEW_DETAILS" ("WINAME", "CB_RESULT", "SANCTION_OFFICE_NAME", "LOS_NO", "DATE_OF_SANCTION", "SANCTION_USR_ROLE", "ORGANIZATION_TYPE", "BRANCH_NAME", "GENERATED_DATE", "LOAN_ACC_NO", "ACC_OPEN_DATE", "CUSTOMER_NAME", "DOB", "AGE", "FACILITY", "PURPOSE_OF_LOAN", "OCCUPATION_TYPE", "OCCUPATION_SUBTYPE", "ACTUAL_REPAYMENT_PERIOD", "APPROVED_LOAN_AMOUNT", "ACCTNUMBER", "SANCTIONED_BY", "B_NETWORTH", "ROI", "CO_APPLICANT", "NPA_PERCENTAGE_BRANCH", "DESCRIPTION", "NTHPERCENT", "TUSCORE", "CBSCORE", "CO_TUSCORE", "CO_CBSCORE", "B_CIBIL_DATE", "B_EXP_DATE", "CB_CIBIL_DATE", "CB_EXP_DATE", "CRG_SCORE", "CO_CRG_SCORE", "CRG_RISK_TIER", "CO_CRG_RISKTIER", "SECTION_REMARKS", "CIRCLE_NAME", "RO_NAME", "CO_NAME", "BRANCH_CODE", "PRODUCT_NAME", "INCOME", "EMI", "SECURITY", "BOR_NAME", "COBOR_NAME", "GUAR_NAME", "CATEGORY", "COBOR_DOB", "COBOR_AGE", "GUAR_DOB", "GUAR_AGE", "BOR_DOB", "BOR_AGE", "RETIREMENT_DATE", "REMAINING_SERVICE_MONTHS", "BOR_SB_ACCOUNT", "COBOR_SB_ACCOUNT", "GUAR_SB_ACCOUNT" ,"BOR_INCOME","COBOR_INCOME","GUAR_INCOME") 
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         
DEFAULT COLLATION "USING_NLS_COMP"  AS 
  SELECT a.pid AS winame,
  CASE
        WHEN EXISTS (SELECT 1 FROM los_nl_basic_info WHERE pid=a.pid and
        APPLICANTTYPE = 'CB' and rownum='1')
        THEN 'CB Exists'
        ELSE 'No data'
    END AS CB_RESULT,
       sn.BRANCHNAME_CITY as SANCTION_OFFICE_NAME,
        TRIM(LEADING '0' FROM REGEXP_SUBSTR(o.pid, '[0-9]+$')) as LOS_NO,
        TO_CHAR(TO_DATE(o.ENTRY_DATE_TIME, 'YYYY-MM-DD HH24:MI:SS'), 'DD-MM-YYYY') as DATE_OF_SANCTION,
      sn.SANCTIONUSERDES as SANCTION_USR_ROLE,
       d.ORG_LEVEL as ORGANIZATION_TYPE,
CASE
        WHEN UPPER(mb.CPC_BRN_FUNC) = 'END TO END'
            THEN mb .BRANCHNAME
        WHEN UPPER(mb.CPC_BRN_FUNC) = 'SANCTION ALONE'
            THEN mb.RAH_NAME
        ELSE NULL
        END AS BRANCHNAME,
       TO_CHAR(SYSDATE, 'DD-MM-YYYY') AS GENERATED_DATE,
       loan.LOANACCOUNTNO as LOAN_ACC_NO,
       loan.LOANACCOPENINGDATE as ACC_OPEN_DATE, 
        CASE WHEN a.ENTITYTYPE = 'NI'
        THEN TO_CHAR(ni.BORROWERNAME)
        ELSE TO_CHAR(e.FIRSTNAME || ' ' || REPLACE(e.MIDDLENAME, 'null', '') || ' ' || REGEXP_REPLACE(e.LASTNAME, '{}'))
        END,
        CASE WHEN a.ENTITYTYPE = 'NI'
        THEN NULL
        ELSE TO_CHAR(e.DOB, 'DD-MM-YYYY')
        END,
        CASE WHEN a.ENTITYTYPE = 'NI'
        THEN NULL
        ELSE e.AGE
        END,
 CASE
     WHEN TO_CHAR(g.SUBPRODUCT) = 'CANFOUR' THEN 'CANARA VEHICLE 4 WHEELER'
      WHEN TO_CHAR(g.SUBPRODUCT) = 'CANTWO' THEN 'CANARA VEHICLE 2 WHEELER'
      WHEN TO_CHAR(g.SUBPRODUCT) = 'CANFOURG' THEN 'CANARA VEHICLE GREEN 4 WHEELER'
      WHEN TO_CHAR(g.SUBPRODUCT) = 'CANFOURA' THEN 'CANARA VEHICLE 4 WHEELER - AGRICULTURIST'
      WHEN TO_CHAR(g.SUBPRODUCT) = 'CANFOURGA' THEN 'CANARA VEHICLE GREEN 4 WHEELER - AGRICULTURIST'
      ELSE TO_CHAR(g.SUBPRODUCT)
      END AS FACILITY ,
      pur.PURPOSENAME AS PURPOSE_OF_LOAN,
  CASE
    WHEN x.OCCUPATIONTYPE is not null
    THEN TO_CHAR(x.OCCUPATIONTYPE)
    ELSE TO_CHAR(f.OCCUPATIONTYPE) 
    END as OCCUPATION_TYPE,
  CASE
    WHEN y.OCCSUBTYPE is not null
    THEN TO_CHAR(y.OCCSUBTYPE)
    ELSE TO_CHAR(f.OCCUPATIONSUBTYPE) 
    END as OCCUPATION_SUBTYPE,
    f.CATEGORY AS CATEGORY,
       h.TENURE AS ACTUAL_REPAYMENT_PERIOD,
       h.APPROVED_LOANAMOUNT AS APPROVED_LOAN_AMOUNT,
       
       
       
       
       
       
       l.ACCTNUMBER AS ACCTNUMBER,
    CASE
    WHEN UPPER(x.OCCUPATIONTYPE) LIKE '%SALARIED%'
    THEN TO_CHAR(f.RETIREMENTDATE,'DD-MM-YYYY')
END AS RETIREMENT_DATE,

CASE
    WHEN UPPER(x.OCCUPATIONTYPE) LIKE '%SALARIED%'
    THEN TO_CHAR(f.RESIDUALPERIOD)
END AS REMAINING_SERVICE_MONTHS,
        sn.SANCTIONUSERNAME,
       i.TOTOUTSTANDING,
       h.ROI AS ROI,
      (SELECT 
    LISTAGG(
        TRIM(
            x.firstname || ' ' ||
            REPLACE(x.middlename, 'null', '') || ' ' ||
            REGEXP_REPLACE(x.lastname, '{}')
        ),
        ', '
    ) WITHIN GROUP (ORDER BY x.firstname) AS CB_FULLNAME
FROM LOS_L_BASIC_INFO_I x
JOIN LOS_NL_BASIC_INFO y
    ON x.f_key = y.f_key
WHERE y.pid=a.pid and y.APPLICANTTYPE != 'B'
GROUP BY y.pid) AS CO_APPLICANT,
       m.NPA_PERCENTAGE_BRANCH,
       CASE WHEN n.DESCRIPTION IS NOT NULL AND TRIM(n.DESCRIPTION) != '' 
       THEN TO_CHAR(n.DESCRIPTION)
       ELSE 'Not Available'  END AS DESCRIPTION,
       h.NETTAKEHOMEASPERUSER,
       fun_getCibil(a.pid) AS TUSCORE,
       fun_getCibilScore(a.pid) AS CBSCORE,
       fun_getCibil_Co_Borrower(a.pid)AS CO_TUSCORE,
       fun_CO_getCibilScore(a.pid) AS CO_CBSCORE,
       BUREAU.B_CIBIL_DATE as B_CIBIL_DATE, --for Borrower CIBIL date
       BUREAU.B_EXP_DATE as B_EXP_DATE, --for Borrower Experian date
       NVL(BUREAU.CB_CIBIL_DATE, 'Not Available') AS CB_CIBIL_DATE,    --for CoBorrower CIBIL date
       NVL(BUREAU.CB_EXP_DATE, 'Not Available')  CB_EXP_DATE,   --for CoBorrower Experian date
       s.TOTALMARKESSECURED  as CRG_SCORE,
       cb_crg.TOTALMARKESSECURED  AS CO_CRG_SCORE,
       s.RISKTIER as CRG_RISK_TIER,
       cb_crg.RISKTIER AS CO_CRG_RISKTIER,
       m.SECTION_REMARKS_CLOB as SECTION_REMARKS,
       d.CO_NAME as CIRCLE_NAME,
       ' 'as RO_NAME,
       ' 'as CO_NAME,
        sn.SANCTIONUSERNUM as BRANCH_CODE,
        o.LOAN_SELECTED as PRODUCT_NAME,
        h.AVERAGEGROSSINCOME as INCOME,
        (
 SELECT LISTAGG(m.NETMONTHLYINCOME, ', ')
        WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_NL_PL_MINCOME m
   ON b.F_KEY = m.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'B'
) AS BOR_INCOME,

(
 SELECT LISTAGG(m.NETMONTHLYINCOME, ', ')
        WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_NL_PL_MINCOME m
   ON b.F_KEY = m.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'CB'
) AS COBOR_INCOME,

(
 SELECT LISTAGG(m.NETMONTHLYINCOME, ', ')
        WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_NL_PL_MINCOME m
   ON b.F_KEY = m.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'G'
) AS GUAR_INCOME,
        
        GETAMOUNTFIRSTINSTALLMENT(a.pid)as EMI,
        cv.ASSETMANUFACTURER ||'-' || cv.VEHICLEVARIANT || '-' || cv.ASSETMODEL as SECURITY , 
CASE
    WHEN a.ENTITYTYPE = 'NI'
    THEN TO_CHAR(ni.BORROWERNAME)
    ELSE TO_CHAR(
            e.FIRSTNAME || ' ' ||
            REPLACE(e.MIDDLENAME,'null','') || ' ' ||
            REGEXP_REPLACE(e.LASTNAME,'{}')
         )
END AS BOR_NAME,
(
    SELECT LISTAGG(
            TRIM(
                x.FIRSTNAME || ' ' ||
                REPLACE(x.MIDDLENAME,'null','') || ' ' ||
                NVL(x.LASTNAME,'')
            ),
            ', '
           ) WITHIN GROUP (ORDER BY x.INSERTIONORDERID)
    FROM LOS_L_BASIC_INFO_I x
    JOIN LOS_NL_BASIC_INFO y
      ON x.F_KEY = y.F_KEY
    WHERE y.PID = a.PID
      AND y.APPLICANTTYPE = 'CB'
) AS COBOR_NAME,
(
    SELECT LISTAGG(
            TRIM(
                x.FIRSTNAME || ' ' ||
                REPLACE(x.MIDDLENAME,'null','') || ' ' ||
                NVL(x.LASTNAME,'')
            ),
            ', '
           ) WITHIN GROUP (ORDER BY x.INSERTIONORDERID)
    FROM LOS_L_BASIC_INFO_I x
    JOIN LOS_NL_BASIC_INFO y
      ON x.F_KEY = y.F_KEY
    WHERE y.PID = a.PID
      AND y.APPLICANTTYPE = 'G'
) AS GUAR_NAME,

(
 SELECT TO_CHAR(i.DOB,'DD-MM-YYYY')
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_L_BASIC_INFO_I i
   ON b.F_KEY = i.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'B'
   AND ROWNUM = 1
) AS BOR_DOB,

(
 SELECT i.AGE
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_L_BASIC_INFO_I i
   ON b.F_KEY = i.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'B'
   AND ROWNUM = 1
) AS BOR_AGE,

(
 SELECT LISTAGG(
        TO_CHAR(i.DOB,'DD-MM-YYYY'),
        ', '
       ) WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_L_BASIC_INFO_I i
   ON b.F_KEY = i.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'CB'
) AS COBOR_DOB,

(
 SELECT LISTAGG(
        TO_CHAR(i.AGE),
        ', '
       ) WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_L_BASIC_INFO_I i
   ON b.F_KEY = i.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'CB'
) AS COBOR_AGE,

(
 SELECT LISTAGG(
        TO_CHAR(i.DOB,'DD-MM-YYYY'),
        ', '
       ) WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_L_BASIC_INFO_I i
   ON b.F_KEY = i.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'G'
) AS GUAR_DOB,

(
 SELECT LISTAGG(
        TO_CHAR(i.AGE),
        ', '
       ) WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_L_BASIC_INFO_I i
   ON b.F_KEY = i.F_KEY
 WHERE b.PID = a.PID
   AND b.APPLICANTTYPE = 'G'
) AS GUAR_AGE,
(SELECT LISTAGG(p.ACCTNUMBER, ', ')
 WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_NL_CASA_ASSET_VAL p ON b.F_KEY = p.FKEY
 WHERE b.PID = a.PID
 AND b.APPLICANTTYPE = 'B') AS BOR_SB_ACCOUNT,

(SELECT LISTAGG(p.ACCTNUMBER, ', ')
 WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_NL_CASA_ASSET_VAL p ON b.F_KEY = p.FKEY
 WHERE b.PID = a.PID
 AND b.APPLICANTTYPE = 'CB') AS COBOR_SB_ACCOUNT,

(SELECT LISTAGG(p.ACCTNUMBER, ', ')
 WITHIN GROUP (ORDER BY b.INSERTIONORDERID)
 FROM LOS_NL_BASIC_INFO b
 JOIN LOS_NL_CASA_ASSET_VAL p ON b.F_KEY = p.FKEY
 WHERE b.PID = a.PID
 AND b.APPLICANTTYPE = 'G') AS GUAR_SB_ACCOUNT
FROM LOS_NL_BASIC_INFO a
LEFT  JOIN  los_l_sourcinginfo c ON a.pid = c.pid
LEFT JOIN LOS_M_BRANCH mb ON mb.BRANCHCODE = c.PARKINGBRANCHCODE
LEFT  JOIN  LOS_L_BASIC_INFO_I e ON a.f_key = e.f_key
LEFT  JOIN  los_l_basic_info_ni ni ON a.f_key = ni.f_key
LEFT  JOIN  LOS_NL_OCCUPATION_INFO f ON a.f_key = f.f_key
LEFT  JOIN  los_nl_la_finaleligibility h ON a.pid = h.pid
LEFT  JOIN  LOS_NL_AL_NETWORTH i ON a.pid = i.pid and i.APPLICANTTYPE=to_char(a.INSERTIONORDERID)
LEFT  JOIN  los_nl_casa_asset_val l ON a.f_key = l.fkey
LEFT  JOIN  LOS_L_REVIEW m ON a.pid = m.pid
LEFT  JOIN  los_nl_r_scorerating s ON a.pid = s.pid and s.PARTYTYPE=to_char(a.INSERTIONORDERID)
LEFT  JOIN  los_ext_table o ON a.pid=o.pid
LEFT  JOIN  LOS_M_BRANCH d ON LPAD(o.DOCUMENT_AVALABLE, 5, '0') = LPAD(d.branchcode, 5, '0')
LEFT  JOIN  los_nl_proposed_facility g on g.pid=a.pid
LEFT  JOIN  los_nl_collateral_vehicles cv on cv.pid=a.pid
LEFT  JOIN  los_nl_loan_acc_creation loan on loan.pid = a.pid
LEFT  JOIN  los_m_purpose pur on pur.PURPOSECODE = g.LOANPURPOSE
LEFT JOIN (
    SELECT DISTINCT OCCUPATIONCODE, OCCUPATIONTYPE
    FROM los_m_occupation
) x ON x.OCCUPATIONCODE = f.OCCUPATIONTYPE
LEFT JOIN (
    SELECT DISTINCT OCCSUBTYPECODE, OCCSUBTYPE
    FROM los_m_occupation
) y ON y.OCCSUBTYPECODE = f.OCCUPATIONSUBTYPE
LEFT  JOIN  los_nl_deviationbrms n on n.pid=a.pid
LEFT  JOIN  (
    SELECT
        DISTINCT(a.pid) as PID,
        u.EMPLOYEE_FNAME || ' ' || u.EMPLOYEE_LNAME AS BRANCHMAKER_USERNAME,
        u.SCALE_DESC AS BRANCHMAKER_USERDES,
        u.EMPLOYEE_ID AS BRANCHMAKER_USERNUM,
        TO_CHAR(a.SUBMITDATE, 'DD-MM-YYYY') AS BRANCHMAKER_USERDATE,
        x.branchname || ' ' || x.city AS BRANCHNAME_CITY,
        x.BRANCHCODE as BRANCHCODE
    FROM los_nl_action_history a
    INNER JOIN los_m_user u ON a.SUBMITUSER = u.EMPLOYEE_ID
    INNER JOIN los_m_branch x ON x.branchcode = u.office_code
    WHERE a.SUBMITSTAGENAME = 'Branch Maker'
      AND a.DECISION = 'Recommend'
) bm ON bm.pid=a.pid
LEFT  JOIN (
    SELECT
        DISTINCT(a.pid) as PID,
        u.EMPLOYEE_FNAME || ' ' || u.EMPLOYEE_LNAME AS SANCTIONUSERNAME,
        u.SCALE_DESC AS SANCTIONUSERDES,
        u.EMPLOYEE_ID AS SANCTIONUSERNUM,
        TO_CHAR(a.SUBMITDATE, 'DD-MM-YYYY') AS SANCTIONUSERDATE,
        x.branchname || ' ' || x.city AS BRANCHNAME_CITY,
        x.BRANCHCODE as BRANCHCODE
    FROM los_nl_action_history a
    INNER JOIN los_m_user u ON a.SUBMITUSER = u.EMPLOYEE_ID
    INNER JOIN los_m_branch x ON x.branchcode = u.office_code
    
    WHERE a.SUBMITSTAGENAME = 'Sanction'
      AND a.DECISION = 'Approval'
) sn ON sn.pid=a.pid
LEFT  JOIN  (
    SELECT 
        PROCESSINSTANCEID,
        -- Borrower CIBIL
        MIN(CASE 
              WHEN BUREAUTYPE = 'CB' AND APPLICANT_TYPE = 'B'
              THEN TO_CHAR(DTINSERTED,'DD-MM-YYYY')
            END) AS B_CIBIL_DATE,
        -- Borrower Experian
        MIN(CASE 
              WHEN BUREAUTYPE = 'EX' AND APPLICANT_TYPE = 'B'
              THEN TO_CHAR(DTINSERTED,'DD-MM-YYYY')
            END) AS B_EXP_DATE,
        -- Co-Borrower CIBIL
        MIN(CASE 
              WHEN BUREAUTYPE = 'CB' AND APPLICANT_TYPE = 'CB'
              THEN TO_CHAR(DTINSERTED,'DD-MM-YYYY')
            END) AS CB_CIBIL_DATE,
        -- Co-Borrower Experian
        MIN(CASE 
              WHEN BUREAUTYPE = 'EX' AND APPLICANT_TYPE = 'CB'
              THEN TO_CHAR(DTINSERTED,'DD-MM-YYYY')
            END) AS CB_EXP_DATE
    FROM los_can_ibps_bureaucheck
    GROUP BY PROCESSINSTANCEID
)BUREAU
 ON BUREAU.PROCESSINSTANCEID = a.pid
 LEFT JOIN (
    SELECT 
        x.pid,
        x.TOTALMARKESSECURED,
        x.RISKTIER,
        b.INSERTIONORDERID
    FROM LOS_NL_R_SCORERATING x
    JOIN LOS_NL_BASIC_INFO b 
        ON x.pid = b.pid
        AND x.PARTYTYPE = TO_CHAR(b.INSERTIONORDERID)
    WHERE b.APPLICANTTYPE = 'CB'
) cb_crg 
    ON cb_crg.pid = a.pid
where a.APPLICANTTYPE='B'





in this view npa percantage value is comming in tuscore what to do
