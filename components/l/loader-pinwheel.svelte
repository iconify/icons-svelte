<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/f31j-cpil.css';
import '../../css/q/qot46_b6w.css';
import '../../css/c/cy53u9bgb.css';
import '../../css/r/rjg00-qxz.css';
import '../../css/n/n9f8-ac9k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="f31j-cpil wm-k"/><path class="qot46_b6w wm-k"/><path class="cy53u9bgb wm-k"/><path class="rjg00-qxz wm-shine"/><path class="n9f8-ac9k wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-anime:loader-pinwheel" {...props}></Icon>
