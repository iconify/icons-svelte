<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h18ufpzwr.css';
import '../../css/e/eyuxqej-m.css';
import '../../css/u/ucbhwcc9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="h18ufpzwr"/><path class="eyuxqej-m"/><path class="ucbhwcc9p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:water-bottle" {...props}></Icon>
