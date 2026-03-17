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

## Create either in VCF-A or in the supervisor cluster a PVC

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



 2321  k apply -f ./busybox.yaml
 2322  k get pods
 2323  k describe pod block-pod
 2324  cat http-echo.yaml
 2325  ls -ltra
 2326  vi busybox.yaml
 2327  k apply -f ./busybox.yaml
 2328  k describe pod block-pod
 2329  k get pods
 2330  kubectl get pvc,pv,pod
 2331  kubectl exec -it block-pod -- "/bin/sh"
 2332  history
