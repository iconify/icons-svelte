<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ik1skjm5h.css';
import '../../css/g/gevnvjalb.css';
import '../../css/z/zjc1hef7l.css';
import '../../css/i/icfuc1l9i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ik1skjm5h"/><path class="gevnvjalb"/><path class="zjc1hef7l"/><path class="icfuc1l9i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-add-outline" {...props}></Icon>
