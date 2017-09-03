if ps ax | grep -v grep | grep odoo-server > /dev/null

then

    #echo "1"
    DATE=$(date +'%m/%d/%Y %H:%M:%S')
    echo "odoo-server is running well at $DATE" 

else

    #echo "2"
    echo "odoo-server is not running. restarting at $DATE"
    sudo systemctl start odoo-server

fi
