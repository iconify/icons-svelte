<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o2dceybsa.css';
import '../../css/c/clc20tzzv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="o2dceybsa"/><path class="clc20tzzv"/><line x1="10.5" x2="10.5" y1="16.75" y2="21"/><line x1="13.5" x2="13.5" y1="16.75" y2="21"/><line x1="9.5" x2="6.25" y1="13.75" y2="10.5"/><line x1="14.5" x2="17.75" y1="13.75" y2="10.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:child" {...props}></Icon>
