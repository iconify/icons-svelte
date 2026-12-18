<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zd30uqhln.css';
import '../../css/c/ctr4xsb8m.css';
import '../../css/w/w9gl3obap.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zd30uqhln"/><path class="ctr4xsb8m"/><path class="w9gl3obap"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:wallet-check-2" {...props}></Icon>
