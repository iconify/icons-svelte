<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c1gmvpbxq.css';
import '../../css/z/z9l4subxr.css';
import '../../css/s/s602fgb-s.css';
import '../../css/l/lpidw-bur.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c1gmvpbxq"/><path class="z9l4subxr"/><path class="s602fgb-s"/><path class="lpidw-bur"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-happy-bulk" {...props}></Icon>
