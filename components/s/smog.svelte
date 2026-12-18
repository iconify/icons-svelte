<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/izc5ejwqy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="izc5ejwqy"/><line x1="3" x2="9" y1="5.5" y2="5.5"/><line x1="4.5" x2="10" y1="9" y2="9"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:smog" {...props}></Icon>
