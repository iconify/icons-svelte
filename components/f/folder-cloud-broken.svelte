<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/b/b4y6zmbwq.css';
import '../../css/h/h_lfbsfnr.css';
import '../../css/r/rhlcmibha.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="b4y6zmbwq"/><path class="h_lfbsfnr"/><path class="rhlcmibha"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-cloud-broken" {...props}></Icon>
