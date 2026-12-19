<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/w/w48gu7bbh.css';
import '../../css/m/mnb9uhb3j.css';
import '../../css/m/mtn5qzbxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="w48gu7bbh"/><path class="mnb9uhb3j"/><path class="mtn5qzbxa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:nem-xem-broken" {...props}></Icon>
