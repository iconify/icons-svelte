<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/npexi2b6w.css';
import '../../css/x/xtbirvgho.css';
import '../../css/g/g314hu9wf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="npexi2b6w"/><path class="xtbirvgho"/><path class="g314hu9wf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pause-circle-broken" {...props}></Icon>
