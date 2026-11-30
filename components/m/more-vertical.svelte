<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cxjf4bc6z.css';
import '../../css/b/bv5jne_7b.css';
import '../../css/d/d57kqzbic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cxjf4bc6z"/><path class="bv5jne_7b"/><path class="d57kqzbic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:more-vertical" {...props}></Icon>
