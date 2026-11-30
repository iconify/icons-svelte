<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zict2q9lv.css';
import '../../css/r/rw20iabtv.css';
import '../../css/z/zrux1pp9k.css';
import '../../css/p/p5zs01_br.css';
import '../../css/r/rx2yh2b8c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zict2q9lv"/><path class="rw20iabtv"/><path class="zrux1pp9k"/><path class="p5zs01_br"/><path class="rx2yh2b8c"/><path class="zict2q9lv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hd-duotone" {...props}></Icon>
