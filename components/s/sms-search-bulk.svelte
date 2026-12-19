<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p6ru9_b2b.css';
import '../../css/z/zs550_bqu.css';
import '../../css/a/a_n6vsbda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p6ru9_b2b"/><path clip-rule="evenodd" class="zs550_bqu"/><path class="a_n6vsbda"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-search-bulk" {...props}></Icon>
