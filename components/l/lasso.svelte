<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n40eicc2w.css';
import '../../css/v/vyx3ms34h.css';
import '../../css/z/zjdc52bxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n40eicc2w wm-k"/><circle class="vyx3ms34h wm-k"/><path class="wm-a zjdc52bxa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lasso" {...props}></Icon>
