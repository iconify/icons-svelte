<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/ny4ybqbzc.css';
import '../../css/j/jljx_1btf.css';
import '../../css/a/ahoy17bma.css';
import '../../css/u/uhjzkac9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ny4ybqbzc"/><path class="jljx_1btf"/><path class="ahoy17bma"/><path class="uhjzkac9z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ranking-broken" {...props}></Icon>
