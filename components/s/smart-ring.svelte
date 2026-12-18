<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fo0zoj3dt.css';
import '../../css/s/s49wpp4di.css';
import '../../css/f/ft4v4sbye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fo0zoj3dt"/><path class="s49wpp4di"/><path class="ft4v4sbye"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:smart-ring" {...props}></Icon>
