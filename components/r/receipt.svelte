<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sceje0bcj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sceje0bcj"/><line x1="8.5" x2="15.5" y1="8" y2="8"/><line x1="8.5" x2="15.5" y1="11.5" y2="11.5"/><line x1="8.5" x2="12.5" y1="15" y2="15"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:receipt" {...props}></Icon>
