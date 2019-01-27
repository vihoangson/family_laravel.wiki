## Relation ship many to many orm **eloquent**

```
        $k = Kyniem::find(1);
        $t = new Tag;

        $t->name = 'kyniem';
        $t->save();

        try {

            $k->tags()
              ->attach($t);

            $k->tags()
              ->detach($t);

            $k->tags()
              ->sync($t);

            $k->tags()
              ->syncWithoutDetaching($t);

        } catch (\Exception $e) {
            echo $e->getMessage();
            die;
        }
```