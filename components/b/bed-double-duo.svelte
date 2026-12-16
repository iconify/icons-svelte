<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fo73f6bny.css';
import '../../css/q/q2o9d176l.css';
import '../../css/l/lvk83nb7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fo73f6bny"/><path class="q2o9d176l wm-a"/><path class="lvk83nb7b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bed-double-duo" {...props}></Icon>
