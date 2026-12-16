<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/g/gsqrbfrgv.css';
import '../../css/d/dpm02hbhm.css';
import '../../css/u/u4e3f2bfn.css';
import '../../css/g/gwje9mbpl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="gsqrbfrgv"/><path class="dpm02hbhm wm-k"/><path class="u4e3f2bfn wm-k"/><path class="gwje9mbpl wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:squirrel-sketch" {...props}></Icon>
