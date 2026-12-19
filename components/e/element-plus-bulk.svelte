<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/z15eqwb2b.css';
import '../../css/i/ile1xqb1x.css';
import '../../css/j/jbxlrgbvx.css';
import '../../css/c/cnsscxbal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z15eqwb2b"/><path class="ile1xqb1x"/><path class="jbxlrgbvx"/><path class="cnsscxbal"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:element-plus-bulk" {...props}></Icon>
