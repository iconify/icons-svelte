<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/a8yervbef.css';
import '../../css/o/ocsc2fb7j.css';
import '../../css/z/zyzndac2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="a8yervbef wm-k"/><path class="ocsc2fb7j wm-k"/><path class="wm-a zyzndac2u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:plumbob-sketch" {...props}></Icon>
