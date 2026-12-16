<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/skysjxbuf.css';
import '../../css/b/b9zf5hb9i.css';
import '../../css/n/nhvfj6hnf.css';
import '../../css/s/stvxzvfvb.css';
import '../../css/h/h6_bi0bnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="skysjxbuf wm-k"/><path class="b9zf5hb9i wm-a"/><path class="nhvfj6hnf wm-shadow"/><path class="stvxzvfvb wm-k"/><path class="h6_bi0bnd wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lamp-ceiling-engrave" {...props}></Icon>
