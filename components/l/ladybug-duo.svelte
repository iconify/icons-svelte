<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n_c91acne.css';
import '../../css/d/d81hddcco.css';
import '../../css/d/d3mku6a7l.css';
import '../../css/x/x5s3xb9ga.css';
import '../../css/h/hiyrd6cfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n_c91acne"/><path class="d81hddcco wm-a"/><path class="d3mku6a7l wm-a"/><path class="x5s3xb9ga"/><path class="hiyrd6cfj wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:ladybug-duo" {...props}></Icon>
