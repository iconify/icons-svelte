<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/d/dc0gfbjei.css';
import '../../css/w/w9113jqvj.css';
import '../../css/z/zm3rykbzv.css';
import '../../css/s/satvm6rah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="dc0gfbjei"/><path class="w9113jqvj wm-shine"/><path class="wm-k zm3rykbzv"/><path class="satvm6rah wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:coins" {...props}></Icon>
