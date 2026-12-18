<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jys-4_vyg.css';
import '../../css/y/yukx6eb0d.css';
import '../../css/p/pf9lljb4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jys-4_vyg"/><circle class="yukx6eb0d"/><path class="pf9lljb4z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:story-plus" {...props}></Icon>
