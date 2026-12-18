<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hqv7abc5t.css';
import '../../css/a/a77d6tbwf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hqv7abc5t"/><line x1="5" x2="13" y1="11.5" y2="11.5"/><line x1="5" x2="13" y1="15.5" y2="15.5"/><path class="a77d6tbwf"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:silo" {...props}></Icon>
