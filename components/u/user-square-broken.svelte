<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cvdxvioxm.css';
import '../../css/l/ltpk4vtrt.css';
import '../../css/n/n-om-ccpu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cvdxvioxm"/><path class="ltpk4vtrt"/><path class="n-om-ccpu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-square-broken" {...props}></Icon>
