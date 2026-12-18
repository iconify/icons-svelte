<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ud5ufibhj.css';
import '../../css/z/zgau9oblh.css';
import '../../css/z/z3x8o5bik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ud5ufibhj"/><circle class="zgau9oblh"/><path class="z3x8o5bik"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:break-time" {...props}></Icon>
