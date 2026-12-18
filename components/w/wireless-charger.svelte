<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fz-sve5ua.css';
import '../../css/g/gtl74zs9g.css';
import '../../css/l/lzpoad8oa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fz-sve5ua"/><path class="gtl74zs9g"/><path class="lzpoad8oa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wireless-charger" {...props}></Icon>
