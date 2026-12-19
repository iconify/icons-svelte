<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r_scxm0_t.css';
import '../../css/a/a8835xb0o.css';
import '../../css/h/he4r7mznz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r_scxm0_t"/><path class="a8835xb0o"/><path class="he4r7mznz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:save-add-bulk" {...props}></Icon>
