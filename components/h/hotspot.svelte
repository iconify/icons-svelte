<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/o/o5__hii-l.css';
import '../../css/k/kqif1gbrr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="k5cuun4bu"/><circle class="o5__hii-l"/><path class="kqif1gbrr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hotspot" {...props}></Icon>
