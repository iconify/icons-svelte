<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/janmvuicj.css';
import '../../css/m/mho2msfkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="janmvuicj"/><line x1="4" x2="20" y1="13" y2="13"/><line x1="10" x2="14" y1="17" y2="17"/><path class="mho2msfkm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:air-fryer" {...props}></Icon>
