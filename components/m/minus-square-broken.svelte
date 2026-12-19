<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lnmy3ubve.css';
import '../../css/c/cgo5e-bwh.css';
import '../../css/g/gre1xx5ji.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lnmy3ubve"/><path class="cgo5e-bwh"/><path class="gre1xx5ji"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:minus-square-broken" {...props}></Icon>
