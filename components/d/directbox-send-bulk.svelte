<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/o8mvqbblu.css';
import '../../css/v/vzvx-fbol.css';
import '../../css/v/v0wj94bqg.css';
import '../../css/c/ckgr_tzft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="o8mvqbblu"/><path class="vzvx-fbol"/><path class="v0wj94bqg"/><path class="ckgr_tzft"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:directbox-send-bulk" {...props}></Icon>
