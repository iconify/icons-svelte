<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w-u1ikbnw.css';
import '../../css/e/erdn33b8a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="w-u1ikbnw"/><line x1="13.5" x2="13.5" y1="7" y2="17"/><line x1="6" x2="10" y1="12" y2="12"/><path class="erdn33b8a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:split-button" {...props}></Icon>
