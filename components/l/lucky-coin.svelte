<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/w/wtrv8b7py.css';
import '../../css/r/rj8r1h_gn.css';
import '../../css/g/g4pfs1b7m.css';
import '../../css/m/mariqqh8d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="wtrv8b7py"/><path class="rj8r1h_gn wm-shine"/><path class="g4pfs1b7m wm-k"/><path class="mariqqh8d wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:lucky-coin" {...props}></Icon>
