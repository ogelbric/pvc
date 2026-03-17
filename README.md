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
### Here is the yaml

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









```
 2307  k get pvc
 2308  ls -ltra
 2309  cat lab-pvc-sup-cluster.yaml
 2310  ls -ltra
 2311  vi lab-pv-cluster.yaml
 2312  vi lab-pvc-cluster.yaml
 2313  vi busybox.yaml
 2314  k get pvc
 2315  k get clusters
 2316  k config use-context k8-cl-stor-ns20000-01
 2317  k get nodes
 2318  ls -ltra
 2319  k apply -f ./lab-pv-cluster.yaml
 2320  k apply -f ./lab-pvc-cluster.yaml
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
