<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/upbek-yiw.css';
import '../../css/s/s0nimabca.css';
import '../../css/k/k6-f20biu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="upbek-yiw"/><path class="s0nimabca"/><path class="k6-f20biu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sidebar-right-broken" {...props}></Icon>
