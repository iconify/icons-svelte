<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e7mxn6b3m.css';
import '../../css/d/de3831x-m.css';
import '../../css/l/l455612mj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e7mxn6b3m"/><rect class="de3831x-m"/><circle class="l455612mj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sd-card-reader" {...props}></Icon>
