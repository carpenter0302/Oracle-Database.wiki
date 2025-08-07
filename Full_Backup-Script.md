# Init Oracle Env
ORACLE_SID="oddmes"
ORACLE_BASE="/opt/oracle"
ORACLE_HOME="$ORACLE_BASE/product/10.2.0/db_1"
LD_LIBRARY_PATH="$ORACLE_HOME/lib"
CLASSPATH="$ORACLE_HOME/JRE:$ORACLE_HOME/jlib:$ORACLE_HOME/rdbms/jlib"
export ORACLE_SID ORACLE_BASE ORACLE_HOME LD_LIBRARY_PATH CLASSPATH

# Add the line to prevent the following msg.
# 'TERM environment variable not set'
#
export TERM=${TERM:-dumb}

# Backup vars
BACKUP_FULL_DEST="/backup/${ORACLE_SID}/db_full"
KEEP_FULL=2   # Note: this must be equal or larger to RMAN_KEEP
COMPRESS="N"
RMAN_KEEP=2

# Email Notify
EMAIL_ADDR="alanghsu@winfoundry.com"
SCRIPTNAME=`basename $0`
MAIL_CMD="/bin/mail"

# Misc
today="$(date +'%Y-%m-%d')"
nowtime="$(date +'%T')"
workdir=$( cd $( dirname "$0" ) && pwd )
[ -d $workdir/run ] || mkdir $workdir/run
script_pid="$workdir/run/${SCRIPTNAME}.${ORACLE_SID}.pid"

Usage(){
    echo
    echo "Usage: $0 "
    echo "For example: $0 "
    echo 
}

ToLower() {
    echo $1 | tr "[:upper:]" "[:lower:]"
}

ToUpper() {
    echo $1 | tr "[:lower:]" "[:upper:]"
 }

CheckDIR() {
    echo "-> Checking the directory <$1>..."
    if [ ! -d  $1 ]
    then
        echo -e "Error: The directory $1 not found!\n"
        Email_Alert "Error: The directory $1 not found!"
        exit 1
    fi
}

Email_Alert() {
    SUBJECT="[WARNING]$1"
    echo "[Info] Sending an email...."
    echo "-- Subject: $SUBJECT"
    EMAIL="IT-SNS<noreply@$HOSTNAME>"
    export EMAIL
    echo -e "
 Hostname: $HOSTNAME
 Check Time: $today $nowtime 
 Message: $1
 Script: $SCRIPTNAME " |
    $MAIL_CMD -s "$SUBJECT" "$EMAIL_ADDR"
}


########################################
# Header
######################################## 
Header(){
    clear
    echo "[Oracle & Backup Variables]"
    echo "   ORACLE_SID            : $ORACLE_SID"
    echo "   ORACLE_BASE           : $ORACLE_BASE"
    echo "   ORACLE_HOME           : $ORACLE_HOME"
    echo "   LD_LIBRARY_PATH       : $LD_LIBRARY_PATH"
    echo "   CLASSPATH             : $CLASSPATH"
    echo "   ---------------------------------------------------"
    echo "   BACKUP_FULL_DEST      : $BACKUP_FULL_DEST"
    echo "   KEEP_FULL             : $KEEP_FULL"
    echo "   COMPRESS              : $COMPRESS"
    echo "   EMAIL_ADDRESS         : $EMAIL_ADDR"
    echo
    sleep 1
}

########################################
# Backup Full DB
########################################
BackupFullDB(){
    rman_dest="${1}/${today}"
    if [ -d $rman_dest ];then
        rm -f $rman_dest/*
    else
        mkdir $rman_dest
    fi

    if [ $COMPRESS = "Y" -o $COMPRESS = "y" ]; then
        rman_compress="compressed"
    else
        rman_compress=""
    fi

    echo -e "\n[Info] Performing full DB backup...[$(date +'%Y-%m-%d %T')]\n"

    $ORACLE_HOME/bin/rman target / nocatalog << RMAN_SESSION
configure retention policy to redundancy ${RMAN_KEEP};
configure controlfile autobackup off;
run {
    backup as ${rman_compress} backupset database format '${rman_dest}/%d_DB_%s_%T_%U.rman' filesperset 5;
    sql 'alter system archive log current';
    backup as backupset archivelog all format '${rman_dest}/%d_ARC_%s_%T_%U.rman' skip inaccessible filesperset 20 delete all input;
    backup current controlfile format '${rman_dest}/%d_CTL_%s_%T_%U.rman';
    backup spfile format '${rman_dest}/%d_SPFILE_%s_%T_%U.rman';
    crosscheck archivelog all;
    delete noprompt force expired archivelog all;
    delete force noprompt obsolete;
}
RMAN_SESSION

retval=$?
if [ $retval -ne 0 ];then
    Email_Alert "Error: RMAN backup for FULL mode failed!"
fi

}

CleanUp() {
    bk_dir="$1"
    echo "[Info] Purging the old full backup files... [$(date +'%Y-%m-%d %T')]"
    cd $bk_dir
    total=$(ls -lt | grep  "^d" | grep -v "^total" | wc -l)
    tail_num=$(( $total - $KEEP_FULL ))
    #echo "total=$total"
    #echo "tail_num=$tail_num"
    if [ $tail_num -gt 0 ];then
    #for f in $(ls -lt | grep "^d" | tail -$tail_num | awk -F ' ' '{print $9}')
        for f in $(ls -l | grep "^d" | sort -r -k9,9 | tail -$tail_num | awk -F ' ' '{print $9}')
        do
            #echo "- Removed: $f/"
            rm -rvf $f/
        done
    fi
}

########################################
# End
######################################## 
End(){
    echo -e "\n[Info] $0 Ended  [$(date +'%Y-%m-%d %T')]\n"
}


# Checking if the process is running
if [ ! -e $script_pid ];then
    RUNCOUNT=0
else
    RMANPID=`cat $script_pid`
    RUNCOUNT=`ps -fp $RMANPID | grep $SCRIPTNAME | wc -l`
fi

if [ $RUNCOUNT -eq 0 ];then
    echo $$ > $script_pid
else
    echo "Abort: The process is already running..."
    exit 1
fi


# Nain Programs
Header
CheckDIR $BACKUP_FULL_DEST
CleanUp $BACKUP_FULL_DEST
BackupFullDB $BACKUP_FULL_DEST
End