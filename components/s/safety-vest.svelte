<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vjyg-qbtu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vjyg-qbtu"/><line x1="12" x2="12" y1="10" y2="20.5"/><line x1="4.5" x2="19.5" y1="13.5" y2="13.5"/><line x1="4.5" x2="19.5" y1="17" y2="17"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:safety-vest" {...props}></Icon>
