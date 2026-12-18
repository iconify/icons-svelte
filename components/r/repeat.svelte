<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/ogs7pblpc.css';
import '../../css/p/pw-kt6v8d.css';
import '../../css/m/m425lfb8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ogs7pblpc"/><path class="pw-kt6v8d"/><path class="m425lfb8q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:repeat" {...props}></Icon>
