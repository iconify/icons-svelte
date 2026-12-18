<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k80-8wbrh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="13" y1="5" y2="11"/><line x1="3.5" x2="13" y1="12" y2="12"/><line x1="3.5" x2="13" y1="19" y2="13"/><circle class="k80-8wbrh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrows-converge" {...props}></Icon>
