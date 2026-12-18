<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gt6e399ei.css';
import '../../css/i/ieqnn4bqz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="6.5" y1="20" y2="4"/><path class="gt6e399ei"/><line x1="15" x2="19" y1="8" y2="8"/><path class="ieqnn4bqz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sort-alpha-ascending" {...props}></Icon>
