<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/ks7c0diab.css';
import '../../css/d/d1do9fh2l.css';
import '../../css/f/ftmurqk5m.css';
import '../../css/t/tbi0zvb2e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ks7c0diab wm-k"/><path class="d1do9fh2l wm-a"/><path class="ftmurqk5m wm-k"/><path class="tbi0zvb2e wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:snowboard-duo" {...props}></Icon>
