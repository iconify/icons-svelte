<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/w78uambvl.css';
import '../../css/g/gn5f4mpcl.css';
import '../../css/q/qkacyrwvc.css';
import '../../css/a/ar-n7_6fq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="w78uambvl"/><path class="gn5f4mpcl wm-shadow"/><path class="qkacyrwvc"/><path class="ar-n7_6fq wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bluetooth-connected-engrave" {...props}></Icon>
