<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/unt8_q5bx.css';
import '../../css/h/hdqvelbsp.css';
import '../../css/f/f7i5tebka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="unt8_q5bx"/><circle class="hdqvelbsp"/><path class="f7i5tebka"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:holding-hands" {...props}></Icon>
