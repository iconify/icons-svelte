<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/iecun0b8k.css';
import '../../css/t/tunie4otz.css';
import '../../css/h/hp9jxgk4f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="iecun0b8k"/><path class="tunie4otz"/><path class="hp9jxgk4f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-copy-bulk" {...props}></Icon>
