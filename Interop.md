Reacl components implement React components. Since Reacl components are entirely self-contained and therefore do not rely on global state, interoperability with other React frameworks such as Reagent (and therefore re-frame) or React itself is straightforward. You can use `reacl2.core/react-class` to obtain the React class of a given Reacl class. The following is a minimal example of a Reagent component that uses a Reacl component.

```clojure
(reacl/defclass reacl-component
  this
  app-state
  []

  render
  (dom/div
    "A reacl component"))

(defn reagent-component []
  [:div
    [:h1 "A reagent component"]
    [(reagent/adapt-react-class
        (reacl/react-class reacl-component))]])
```