<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/on2gcab4k.css';
import '../../css/h/hx5rp4bzs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="on2gcab4k"/><line x1="4.75" x2="19.25" y1="10" y2="10"/><path class="hx5rp4bzs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:soda" {...props}></Icon>
