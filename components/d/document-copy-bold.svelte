<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/ta4se0wkt.css';
import '../../css/t/tunie4otz.css';
import '../../css/h/hp9jxgk4f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ta4se0wkt"/><path class="tunie4otz"/><path class="hp9jxgk4f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-copy-bold" {...props}></Icon>
