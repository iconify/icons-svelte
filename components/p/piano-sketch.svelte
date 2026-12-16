<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/ujez7nbam.css';
import '../../css/b/brbundbdm.css';
import '../../css/i/is63x-bjx.css';
import '../../css/m/mx-c9klpe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ujez7nbam"/><path class="brbundbdm wm-k"/><path class="is63x-bjx wm-k"/><path class="mx-c9klpe wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:piano-sketch" {...props}></Icon>
