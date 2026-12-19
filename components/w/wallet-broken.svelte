<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r40hkhxxs.css';
import '../../css/n/nse2gjbxc.css';
import '../../css/n/nlfqqub6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r40hkhxxs"/><path class="nse2gjbxc"/><path class="nlfqqub6j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-broken" {...props}></Icon>
