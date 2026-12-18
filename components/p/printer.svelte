<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z5hej4bfb.css';
import '../../css/c/c0ep9bc6s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z5hej4bfb"/><rect class="c0ep9bc6s"/><line x1="9.5" x2="14.5" y1="17.25" y2="17.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:printer" {...props}></Icon>
