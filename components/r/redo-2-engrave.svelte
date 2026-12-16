<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/b/b7sn9gb_t.css';
import '../../css/a/aig-dbq-n.css';
import '../../css/b/btak0hk8u.css';
import '../../css/p/phupejbje.css';
import '../../css/o/oqv7ebbvz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="b7sn9gb_t wm-k"/><path class="aig-dbq-n wm-a"/><path class="btak0hk8u wm-shadow"/><path class="phupejbje wm-k"/><path class="oqv7ebbvz wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:redo-2-engrave" {...props}></Icon>
