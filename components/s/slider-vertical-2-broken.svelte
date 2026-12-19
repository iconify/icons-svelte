<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zhs66acgm.css';
import '../../css/e/ecv3xmb4a.css';
import '../../css/d/deb93xm-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zhs66acgm"/><path class="ecv3xmb4a"/><path class="deb93xm-e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-vertical-2-broken" {...props}></Icon>
