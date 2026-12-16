<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/s/s6q27qb3v.css';
import '../../css/i/ia3xdqbsn.css';
import '../../css/t/tsi161bqh.css';
import '../../css/c/c8vzifbmc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="s6q27qb3v"/><path class="ia3xdqbsn wm-k"/><path class="tsi161bqh wm-a"/><path class="c8vzifbmc wm-deco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:chart-scatter" {...props}></Icon>
