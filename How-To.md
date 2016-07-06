# How To
In this page, we will show you how to build an application with *MVC*.

## GitHub Search

Let's make a simple GitHub repository searching application.

First, define data structures we need.

These are *events* what user can make.
```swift
enum GitHubSearchEvent {
    case ChangeSearchText(String) // User changes search text
    case SelectRepository(Repository) // User selects a repository from search results.
}    
```

These are *actions* (model commands) what controller can make.
```swift
enum GitHubSearchAction {
    case UpdateQuery(String?) // Update query for searching
    case UpdateRepositories([Repository]) // Update repository list
    case RepositoriesError(ErrorType) // Set error
}
```

And these are *states* that model can have.
```swift
enum RepositoriesState {
    case Some([Repository]) // Repositories exist
    case Error(ErrorType) // Error occurred
}

struct GitHubSearchState {
    let query: String? // Current query
    let repositories: RepositoriesState // Current state for repository list
}
```

Oh, the definition of `Repository` is here

```swift
struct Repository {
    let name: String
    let fullName: String
    let htmlURL: String
}
```

And this is an REST client for GitHub.

```swift
import UIKit
import RxSwift
import Alamofire
import RxAlamofire

public struct GitHubAPI {
    let manager: Manager
    
    func searchRepo(key: String) -> Observable<[Repository]> {
        let URL = NSURL(string: "https://api.github.com/search/repositories")!
        return manager.rx_JSON(.GET, URL, parameters: ["q": key]).map { data in
            if let data = data as? Dictionary<String, NSObject> {
                let items = data["items"]
                if let items = items as? [Dictionary<String, NSObject>] {
                    return items.map{ item in
                        let name = item["name"]?.description ?? ""
                        let fullName = item["full_name"]?.description ?? ""
                        let htmlURL = item["html_url"]?.description ?? ""
                        return Repository(name: name, fullName: fullName, htmlURL: htmlURL)
                    }
                }
            }
            return []
        }
    }
}
```

And now, let's make a controller.

```swift
import Foundation
import RxSwift
import RxCocoa
import Alamofire
import RxMVC


protocol GitHubSearchControllerDelegate: class {
    func openURL(url: NSURL)
}

struct GitHubSearchController: FlatMapController {
    typealias Event = GitHubSearchEvent
    typealias Action = GitHubSearchAction
    
    var flatMapType = FlatMapType.Latest
    
    weak var delegate: GitHubSearchControllerDelegate?
    
    init(delegate: GitHubSearchControllerDelegate) {
        self.delegate = delegate
    }
    
    func flatMapEventToAction(event: Event) -> Observable<Action> {
        switch event {
        case .ChangeSearchText(let text):
            let query = text.stringByTrimmingCharactersInSet(NSCharacterSet.whitespaceCharacterSet())
            if query == "" {
                return Observable.of(Action.UpdateQuery(nil), Action.UpdateRepositories([]))
            } else {
                return Observable.just(Action.UpdateQuery(query)).concat(
                    GitHubAPI(manager: Manager.sharedInstance).searchRepo(query).map { repositories in
                        return Action.UpdateRepositories(repositories)
                    }.asDriver(onErrorRecover: { (error) -> Driver<Action> in
                        return Driver.just(Action.RepositoriesError(error))
                    }))
            }
        case .SelectRepository(let repository):
            if let url = NSURL(string: repository.htmlURL) {
                self.delegate?.openURL(url)
            }
            return Observable.empty()
        }
    }
}
```

`FlatMapController` is a kind of *Controller* that converts event into *Action* stream.

`GitHubSearchController` accepts an event.
```swift
```