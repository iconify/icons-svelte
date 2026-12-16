<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/qvvegsb7u.css';
import '../../css/e/erlcazbwp.css';
import '../../css/p/pg42j3b3c.css';
import '../../css/l/l46-o1bsu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="qvvegsb7u"/><path class="erlcazbwp wm-k"/><path class="pg42j3b3c wm-k"/><path class="l46-o1bsu wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hot-dog-sketch" {...props}></Icon>
