<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z9iqubbdo.css';
import '../../css/h/haemuoxkz.css';
import '../../css/l/lrj14zynt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z9iqubbdo"/><path class="haemuoxkz"/><path class="lrj14zynt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:3dcube-broken" {...props}></Icon>
