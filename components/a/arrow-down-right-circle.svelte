<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i8uhqrbsm.css';
import '../../css/g/ggvefzh4f.css';
import '../../css/e/e2ljskbcq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i8uhqrbsm"/><path class="ggvefzh4f"/><path class="e2ljskbcq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:arrow-down-right-circle" {...props}></Icon>
