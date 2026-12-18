<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dkoj9uk9t.css';
import '../../css/o/olxpkrbch.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dkoj9uk9t"/><line x1="7" x2="17" y1="9.5" y2="20.5"/><line x1="17" x2="7" y1="9.5" y2="20.5"/><path class="olxpkrbch"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ironing-board" {...props}></Icon>
