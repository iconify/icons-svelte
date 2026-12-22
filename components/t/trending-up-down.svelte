<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/o/ol2arjwsj.css';
import '../../css/u/uw5yukdbg.css';
import '../../css/w/wxgowpbij.css';
import '../../css/v/vhyom3b_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ol2arjwsj"/><path class="uw5yukdbg"/><path class="wxgowpbij"/><path class="vhyom3b_m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:trending-up-down" {...props}></Icon>
