<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/crk_gxa3y.css';
import '../../css/g/gbgrofbgx.css';
import '../../css/s/smy-2lbbs.css';
import '../../css/j/jiv9g1ifd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="crk_gxa3y"/><path class="gbgrofbgx"/><path class="smy-2lbbs"/><path class="jiv9g1ifd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bluetooth-2-bulk" {...props}></Icon>
