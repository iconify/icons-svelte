<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/h/hi1r23boa.css';
import '../../css/g/g4qxrw1_k.css';
import '../../css/x/xghmgwbew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="hi1r23boa"/><path class="g4qxrw1_k"/><path class="xghmgwbew"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:radar-2-broken" {...props}></Icon>
