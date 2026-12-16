<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/t/tpa3wfbjs.css';
import '../../css/d/dq3zspbim.css';
import '../../css/g/g54hgebzp.css';
import '../../css/w/wb3c7x6fa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="tpa3wfbjs"/><path class="dq3zspbim wm-k"/><path class="g54hgebzp wm-a"/><path class="wb3c7x6fa wm-deco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:rotate-3d" {...props}></Icon>
