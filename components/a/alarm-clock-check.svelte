<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v8sg_tuwg.css';
import '../../css/d/dan62-49z.css';
import '../../css/h/hgmq58j-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v8sg_tuwg"/><path class="dan62-49z"/><line x1="7.25" x2="5.75" y1="18.75" y2="20.5"/><path class="hgmq58j-w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:alarm-clock-check" {...props}></Icon>
