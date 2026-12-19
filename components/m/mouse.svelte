<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fv8koeg2d.css';
import '../../css/m/m99-2_boa.css';
import '../../css/k/k-kwsetci.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fv8koeg2d"/><path class="m99-2_boa"/><path class="k-kwsetci"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mouse" {...props}></Icon>
