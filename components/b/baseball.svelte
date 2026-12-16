<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/j/jbc13cctw.css';
import '../../css/m/mi7icob7y.css';
import '../../css/a/ad9gjac4j.css';
import '../../css/m/m6b3a6uli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="jbc13cctw"/><path class="mi7icob7y wm-shine"/><path class="ad9gjac4j wm-k"/><path class="m6b3a6uli wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:baseball" {...props}></Icon>
