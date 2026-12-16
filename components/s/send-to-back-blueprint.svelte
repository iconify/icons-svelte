<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/h/hpwyw2b2p.css';
import '../../css/p/pqb3rxu8e.css';
import '../../css/c/cf3uzcrzx.css';
import '../../css/i/i99y2ce5j.css';
import '../../css/j/jraeqt6pe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="hpwyw2b2p wm-deco"/><path class="pqb3rxu8e wm-deco"/><path class="cf3uzcrzx wm-deco"/><path class="i99y2ce5j wm-k"/><path class="jraeqt6pe wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:send-to-back-blueprint" {...props}></Icon>
