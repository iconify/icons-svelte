<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/lzay7cbxk.css';
import '../../css/g/gs35kuler.css';
import '../../css/a/aw1fk0bal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="lzay7cbxk wm-k"/><path class="gs35kuler wm-k"/><path class="aw1fk0bal wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hockey-sketch" {...props}></Icon>
