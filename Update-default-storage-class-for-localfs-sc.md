If you are using the local storage option on qubinode use this to update the default storage class to use localfs-sc

```
kubectl patch storageclass localfs-sc -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```