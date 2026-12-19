<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/ow86d7rmj.css';
import '../../css/w/wakkbha5e.css';
import '../../css/i/igb3a5bhh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ow86d7rmj"/><path class="wakkbha5e"/><path class="igb3a5bhh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:hashtag-down-bulk" {...props}></Icon>
