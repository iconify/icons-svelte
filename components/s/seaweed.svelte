<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i1424dnei.css';
import '../../css/f/fwhgl3kwk.css';
import '../../css/e/eak9hhbqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i1424dnei"/><line x1="3.5" x2="20.5" y1="20.75" y2="20.75"/><circle class="fwhgl3kwk"/><circle class="eak9hhbqf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:seaweed" {...props}></Icon>
