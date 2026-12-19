<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/swhxccbhb.css';
import '../../css/z/zjus2qp1d.css';
import '../../css/y/ynlkj3b5n.css';
import '../../css/k/k6dxt1baa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="swhxccbhb"/><path class="zjus2qp1d"/><path class="ynlkj3b5n"/><path class="k6dxt1baa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-sad-broken" {...props}></Icon>
