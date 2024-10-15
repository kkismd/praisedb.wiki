聖句の新しい版を取り込むスクリプト

```ruby
# rbs_inline: enabled

require 'pathname'

class BooksImporter
  VERSIKON_2017 = 3

  BOOK_NAMES = %w[
    gen exod lev num deut josh judg ruth 1sam 2sam 1kgs 2kgs 1chron 2chron ezra neh esther job
    ps prov eccles s_of_s isa jer lam ezek dan hos joel amos obad jonah micah nahum hab zeph hag
    zech mal matt mark luke john acts rom 1cor 2cor gal eph phil col 1thess 2thess 1tim 2tim tit
    philem heb jas 1pet 2pet 1john 2john 3john jude rev
  ].freeze #: Array[String]

  SQL_TEMPLATE = "UPDATE books SET word = '%s' WHERE version = %s AND book_name_id = %s AND chapter = %s AND verse = %s;"

  # 1行のテキストを章番号、節番号、本文に分割する
  # @rbs line: String -- テキストの1行
  # @rbs name: String -- テキストファイルの名前 エラー時の表示用
  # @rbs return: [Integer, Integer, String] -- 章, 節, 本文
  # sample
  #  92<tab>賛歌。安息日のための歌。
  #  92: 1<tab>主に感謝することは　良いことです。　いと高き方よ　あなたの御名をほめ歌うことは。
  def parse_line(line, name)
    # 本文を分割する
    head, body = line.strip.split("\t", 2)
    raise "format error: #{name} #{line}" unless head

    # 章番号と節番号を取り出す
    chapter, verse = head.split(':').map(&:strip)
    raise "format error: #{name} #{line}" unless chapter

    if verse.nil?
      # 数字が1個しかない場合
      if 'ps'
        # 詩篇は各篇の最初の注釈「ダビデによる」等
        verse = 0
      else
        # その他（オバデア, ピレモンなど）は章がないので1章に固定
        verse = chapter
        chapter = 1
      end
    end
    chapter = chapter.to_i
    verse = verse.to_i
    body = body.to_s

    [chapter, verse, body]
  end

  #: (String, Integer) -> void
  def read_file(name, book_id)
    Pathname.new('njb2017_202409').join(name).open do |file|
      file.readlines.each do |line|
        chapter, verse, body = parse_line(line, name)
        # SQL文字列を出力する
        puts generate_sql(VERSIKON_2017, book_id, chapter, verse, body)
      end
    end
  end

  # SQL文字列を生成する
  # @rbs version: Integer -- 聖書の版番号
  # @rbs book_name_id: Integer -- 書番号
  # @rbs chapter: Integer -- 章番号
  # @rbs verse: Integer -- 節番号
  # @rbs word: String -- 本文
  # @rbs return: String -- SQL文字列
  def generate_sql(version, book_name_id, chapter, verse, word)
    sql = sanitize_sql(word)
    format(SQL_TEMPLATE, sql, version, book_name_id, chapter, verse)
  end

  # SQLの文字列をサニタイズする
  # @rbs value: String -- 入力文字列
  # @rbs return: String -- サニタイズされた文字列
  def sanitize_sql(value)
    value.gsub("'", "''")
  end

  #: (?String?) -> void
  def main(book_name = nil)
    puts 'BEGIN TRANSACTION;'
    BOOK_NAMES.each.with_index(1) do |name, book_id|
      next if book_name && name != book_name

      read_file(name, book_id)
    end
    puts 'COMMIT;'
  end
end

BooksImporter.new.main
```