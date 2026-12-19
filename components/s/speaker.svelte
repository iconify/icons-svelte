<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/z/zsmtm9bgp.css';
import '../../css/q/q6synmocd.css';
import '../../css/y/y9l8t9bdu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="zsmtm9bgp"/><path class="q6synmocd"/><path class="y9l8t9bdu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:speaker" {...props}></Icon>
