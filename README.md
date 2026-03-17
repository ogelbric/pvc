# PV / PVC exploration for Supervisor namespaces and VKS clusters

## Looking at storage classes

```
kubectl get sc
NAME                           PROVISIONER              RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
esx1-storage-pol               csi.vsphere.vmware.com   Delete          Immediate              true                   4d23h
esx1-storage-pol-latebinding   csi.vsphere.vmware.com   Delete          WaitForFirstConsumer   true                   4d23h
k8storage (default)            csi.vsphere.vmware.com   Delete          Immediate              true                   4d23h
k8storage-latebinding          csi.vsphere.vmware.com   Delete          WaitForFirstConsumer   true                   4d23h
```

## Create either in VCF-A or in the supervisor cluster a PVC (Volume) 

```
kubectl config use-context namespace2000
kubectl apply -f ./lab-pvc-sup-cluster.yaml
```
### Here is the yaml (lab-pvc-sup-cluster.yaml)

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: volume-claim-abc
  namespace: namespace2000
  annotations:
    csi.vsphere.volume-request-topology: '[{"topology.kubernetes.io/zone":"zone1"}]'
spec:
  volumeMode: Filesystem
  resources:
    requests:
      storage: 1Gi
  storageClassName: k8storage
  accessModes:
    - ReadWriteOnce
```

## In the VKS / guest cluster

```
kubectl config use-context k8-cl-stor-ns20000-01
kubectl get nodes
kubectl apply -f ./lab-pv-cluster.yaml
kubectl apply -f ./lab-pvc-cluster.yaml
```

### Here is the yaml (lab-pv-cluster.yaml)

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: static-vks-block-pv3
  annotations:
    pv.kubernetes.io/provisioned-by: csi.vsphere.vmware.com
spec:
  storageClassName: k8storage
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  claimRef:
    namespace: default
    name: static-vks-block-pvc3
  csi:
    driver: "csi.vsphere.vmware.com"
    volumeAttributes:
      type: "vSphere CNS Block Volume"
    volumeHandle: "volume-claim-abc"
      #  nodeAffinity:
    #    required:
    #      nodeSelectorTerms:
    #        - matchExpressions:
    #            - key: node.cluster.x-k8s.io/esxi-host
    #              operator: In
    #              values:
    #                - vcf-esx1.lab.local
```

### Here is the yaml (lab-pvc-cluster.yaml)

```
apiVersion: v1
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: static-vks-block-pvc3
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: k8storage
  volumeName: static-vks-block-pv3
```

## Looking at the pv and pvc

```
kubectl get pv,pvc
NAME                                    CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS        CLAIM                           STORAGECLASS       VOLUMEATTRIBUTESCLASS   REASON   AGE
persistentvolume/static-vks-block-pv3   1Gi        RWO            Delete           Bound         default/static-vks-block-pvc3   k8storage          <unset>                          24m

NAME                                          STATUS   VOLUME                 CAPACITY   ACCESS MODES   STORAGECLASS       VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/static-vks-block-pvc3   Bound    static-vks-block-pv3   1Gi        RWO            k8storage          <unset>                 24m
```

## Deploying the simple application

```
kubectl apply -f ./http-echo-with-mountpoint.yaml
```

### Here is the yaml (http-echo-with-mountpoint.yaml)

```
apiVersion: v1
kind: Service
metadata:
  labels:
    name: http-echo
  name: http-echo
spec:
  ports:
    - port: 80
  selector:
    app: http-echo
  type: LoadBalancer

---

apiVersion: v1
kind: Pod
metadata:
  name: pod-with-mount-point
spec:
  containers:
  - name: pod-with-mount-point
    image: "gcr.io/boreal-rain-256712/http-echo"
    volumeMounts:
    - name: b-vol
      mountPath: "/demo"
    command: [ "sleep", "1000000" ]
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
      runAsNonRoot: true
      runAsUser: 1000
      seccompProfile:
        type: "RuntimeDefault"
  volumes:
    - name: b-vol
      persistentVolumeClaim:
        claimName: static-vks-block-pvc3
```


## Looking at pv, pvc and pod

```
kubectl get pvc,pv,pod
```
```
NAME                                    CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS        CLAIM                           STORAGECLASS       VOLUMEATTRIBUTESCLASS   REASON   AGE
persistentvolume/static-vks-block-pv3   1Gi        RWO            Delete           Bound         default/static-vks-block-pvc3   k8storage          <unset>                          42m

NAME                                          STATUS   VOLUME                 CAPACITY   ACCESS MODES   STORAGECLASS       VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/static-vks-block-pvc3   Bound    static-vks-block-pv3   1Gi        RWO            k8storage          <unset>                 42m

NAME                       READY   STATUS    RESTARTS   AGE
pod/pod-with-mount-point   1/1     Running   0          6m38s
```

## Looking into the pod to make sure our demo mount point is there

```
kubectl exec -it pod-with-mount-point -- "/bin/sh"
```
```
/app $ df -h
Filesystem                Size      Used Available Use% Mounted on
overlay                  19.3G      5.9G     13.4G  30% /
tmpfs                    64.0M         0     64.0M   0% /dev
/dev/sdb                973.4M     24.0K    906.2M   0% /demo            # <------------------Here it is
/dev/sda3                19.3G      5.9G     13.4G  30% /etc/hosts
/dev/sda3                19.3G      5.9G     13.4G  30% /dev/termination-log
/dev/sda3                19.3G      5.9G     13.4G  30% /etc/hostname
/dev/sda3                19.3G      5.9G     13.4G  30% /etc/resolv.conf
shm                      64.0M         0     64.0M   0% /dev/shm
tmpfs                     2.8G     12.0K      2.8G   0% /run/secrets/kubernetes.io/serviceaccount
tmpfs                     1.9G         0      1.9G   0% /proc/acpi
tmpfs                    64.0M         0     64.0M   0% /proc/interrupts
tmpfs                    64.0M         0     64.0M   0% /proc/kcore
tmpfs                    64.0M         0     64.0M   0% /proc/keys
tmpfs                    64.0M         0     64.0M   0% /proc/latency_stats
tmpfs                    64.0M         0     64.0M   0% /proc/timer_list
tmpfs                     1.9G         0      1.9G   0% /proc/scsi
tmpfs                     1.9G         0      1.9G   0% /sys/firmware

```
