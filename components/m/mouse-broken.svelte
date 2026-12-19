<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jv_xavhxe.css';
import '../../css/m/m99-2_boa.css';
import '../../css/k/k-kwsetci.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jv_xavhxe"/><path class="m99-2_boa"/><path class="k-kwsetci"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mouse-broken" {...props}></Icon>
