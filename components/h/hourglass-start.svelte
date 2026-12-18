<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iylbmbvcj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iylbmbvcj"/><line x1="5" x2="19" y1="3" y2="3"/><line x1="5" x2="19" y1="21" y2="21"/><line x1="6.5" x2="17.5" y1="6.5" y2="6.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hourglass-start" {...props}></Icon>
