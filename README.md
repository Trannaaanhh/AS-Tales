# AS-Tales

AS-Tales là một dự án game **2D top-down shooter** được phát triển bằng Unity. Người chơi di chuyển qua nhiều màn chơi, chiến đấu với các loại kẻ địch, sử dụng vũ khí và vật phẩm hỗ trợ để hoàn thành stage.

## Repository

- Repository chính: [Hungnn1904/Gamin1](https://github.com/Hungnn1904/Gamin1)
- Repository dự án: [Trannaaanhh/AS-Tales](https://github.com/Trannaaanhh/AS-Tales)

## Nội dung chính

- Di chuyển 8 hướng với animation
- Hệ thống bắn súng và đạn
- Pistol, rifle và shotgun
- Object pooling cho đạn
- AI và nhiều loại kẻ địch
- Consumable và power-up
- Tương tác NPC và hộp thoại
- Inventory và HUD
- Chọn nhân vật, tính điểm và chuyển màn
- Tutorial, các stage chính, màn đặc biệt và credit

## Yêu cầu

- Unity `6000.0.40f1` trở lên cùng phiên bản tương thích
- Unity 2D/Universal Render Pipeline
- Git để quản lý source

## Cách chạy dự án

1. Cài Unity Hub và Unity Editor `6000.0.40f1`.
2. Clone repository:

   ```bash
   git clone https://github.com/Hungnn1904/Gamin1.git
   ```

3. Mở Unity Hub, chọn **Add project from disk**.
4. Chọn thư mục `AssWhoppinTales`.
5. Mở scene `Assets/Scenes/Main Menu.unity`.
6. Nhấn **Play** trong Unity Editor.

## Điều khiển

| Hành động | Phím |
| --- | --- |
| Di chuyển | `W`, `A`, `S`, `D` hoặc bàn phím mũi tên |
| Bắn | Chuột trái |
| Mở inventory | `Tab` |
| Dùng vật phẩm 1-3 | `1`, `2`, `3` |
| Tương tác | `E` |
| Chơi lại sau khi game kết thúc | `R` |

## Cấu trúc thư mục

```text
AS-Tales/
├── AssWhoppinTales/       # Unity project
│   ├── Assets/
│   │   ├── Code/          # Script gameplay
│   │   ├── Scenes/        # Các scene của game
│   │   ├── MapTile/       # Tile và map
│   │   └── Game's Asset/  # Asset, sprite và demo
│   ├── Packages/          # Package Unity
│   └── ProjectSettings/   # Cấu hình Unity
└── README.md
```

## Scene chính

- `Main Menu.unity`: màn hình chính
- `Tutorial Stage.unity`: màn hướng dẫn
- `level1_ruincity.unity`: Stage 1
- `Level2_hauntingbunker.unity`: Stage 2
- `level3_cloudrush.unity`: Stage 3
- `Special_level stage.unity`: màn đặc biệt
- `U.I tính điểm và U.I chọn nhân vật.unity`: UI tính điểm và chọn nhân vật
- `Credits scene for ending.unity`: màn kết thúc

## Tài liệu

Tài liệu báo cáo bằng PDF:

- `Tran Duc Anh - Nguyen Nhat Hung Lap trinh Top-Down 2d Shooter dung unity.pdf`

## Tác giả

- Trần Đức Anh
- Nguyễn Nhật Hưng
