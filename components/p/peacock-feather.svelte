<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wi3vfmbif.css';
import '../../css/q/qo6brabbm.css';
import '../../css/t/tua2jd27c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wi3vfmbif"/><circle class="qo6brabbm wm-a"/><circle class="tua2jd27c wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:peacock-feather" {...props}></Icon>
