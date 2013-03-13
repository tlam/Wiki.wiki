1. Drop a collection

        use myproject
        db.players.drop()
1. Mongo not starting

        sudo rm /var/lib/mongodb/mongod.lock
        sudo mongod -f /etc/mongodb.conf  --fork --logpath /var/log/mongodb.log