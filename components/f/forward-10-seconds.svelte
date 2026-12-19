<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e8xq3fwvy.css';
import '../../css/s/sm1rdbb1m.css';
import '../../css/d/dg33mi20g.css';
import '../../css/j/jlvwuwbyu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e8xq3fwvy"/><path class="sm1rdbb1m"/><path class="dg33mi20g"/><path class="jlvwuwbyu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forward-10-seconds" {...props}></Icon>
