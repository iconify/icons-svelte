<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r9r10rr8j.css';
import '../../css/v/v115apbna.css';
import '../../css/i/i4gr2t_9b.css';
import '../../css/z/zawbi9b4u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r9r10rr8j"/><path class="v115apbna"/><path class="i4gr2t_9b"/><path class="zawbi9b4u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:abacus-duo" {...props}></Icon>
