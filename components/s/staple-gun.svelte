<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mmrrwwbft.css';
import '../../css/x/xe7cy4b4f.css';
import '../../css/g/g_5rxpbif.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mmrrwwbft"/><path class="xe7cy4b4f"/><line x1="9.5" x2="20.5" y1="8" y2="5"/><path class="g_5rxpbif"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:staple-gun" {...props}></Icon>
