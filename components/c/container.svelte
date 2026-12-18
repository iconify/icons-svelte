<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bfbpabb-e.css';
import '../../css/j/j1xvqcb0d.css';
import '../../css/g/gxm998r1w.css';
import '../../css/u/ug7yqr2ot.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bfbpabb-e"/><path class="j1xvqcb0d"/><path class="gxm998r1w"/><path class="ug7yqr2ot"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:container" {...props}></Icon>
