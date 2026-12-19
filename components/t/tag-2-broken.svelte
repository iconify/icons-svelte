<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/p/pq-p6dngu.css';
import '../../css/t/t6_9s-iot.css';
import '../../css/d/d8f19abki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="pq-p6dngu"/><path class="t6_9s-iot"/><path class="d8f19abki"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-2-broken" {...props}></Icon>
