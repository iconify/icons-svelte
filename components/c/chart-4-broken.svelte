<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vbrll6dor.css';
import '../../css/u/uul5lobil.css';
import '../../css/w/w4zv2r9ny.css';
import '../../css/k/kcuxw-eml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vbrll6dor"/><path class="uul5lobil"/><path class="w4zv2r9ny"/><path class="kcuxw-eml"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-4-broken" {...props}></Icon>
