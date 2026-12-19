<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lk1y0mm4f.css';
import '../../css/f/fpx4zcb4y.css';
import '../../css/b/bjyvkbolj.css';
import '../../css/p/pxk8jdbsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lk1y0mm4f"/><path class="fpx4zcb4y"/><path class="bjyvkbolj"/><path class="pxk8jdbsj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-send-outline" {...props}></Icon>
