<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/d/dj0b0gxzy.css';
import '../../css/o/oiaffgshw.css';
import '../../css/k/kbeqxrbhv.css';
import '../../css/i/it_edguwx.css';
import '../../css/s/s9u-ycmww.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="dj0b0gxzy"/><path class="oiaffgshw"/><path class="kbeqxrbhv"/><path class="kbeqxrbhv"/><path class="it_edguwx"/><path class="s9u-ycmww"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:routing-broken" {...props}></Icon>
