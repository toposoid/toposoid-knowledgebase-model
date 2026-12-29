# toposoid-knowledgebase-model
This library defines a basic model commonly used in Toposoid projects.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))

[![Build](https://github.com/toposoid/toposoid-knowledgebase-model/actions/workflows/action-main.yml/badge.svg)](https://github.com/toposoid/toposoid-knowledgebase-model/actions/workflows/action-main.yml)

## Requirements
- Scala version 3.3.6   
- Sbt version 1.9.0

## Setup
sbt publishLocal

## Usage
```scala
//A foundational model definitions for describing knowledge in Toposoid.
import com.ideal.linked.toposoid.knowledgebase.model._ 
//Model definitions required for NLP processing in Toposoid.
import com.ideal.linked.toposoid.knowledgebase.nlp.model._
//Model definitions required for document processing in Toposoid.
import com.ideal.linked.toposoid.knowledgebase.document.model._
//Model definitions required for image processing in Toposoid.
import com.ideal.linked.toposoid.knowledgebase.image.model._
//Model definitions required for table processing in Toposoid.
import com.ideal.linked.toposoid.knowledgebase.table.model._
//Model definitions required for the knowledge registration process in Toposoid.
import com.ideal.linked.toposoid.knowledgebase.regist.model._
//Model definitions required for RDB operations during knowledge registration in Toposoid
import com.ideal.linked.toposoid.knowledgebase.regist.rdb.model._
//Model definitions required for Toposoid's vector DB.
import com.ideal.linked.toposoid.knowledgebase.featurevector.model._
//Model definitions required for vector DB search in Toposoid.
import com.ideal.linked.toposoid.knowledgebase.search.model._
```

## Note

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.


## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!

