    oc create configmap dbconfig --from-file=./src/main/java/application.properties -n dev
    oc edit configmap dbconfig

Deployment config update

      volumes:
        - name: dbconfig
          configMap:
            name: dbconfig
          volumeMounts:
          - name: dbconfig
            mountPath: /opt/config/

root permission

      oc adm policy add-scc-to-user anyuid -z default

Looping of curl


       while true;do curl http://welcome-dev.10.91.46.143.nip.io/jersey-mysql/rest/api/; echo " ";sleep 1; done;
      