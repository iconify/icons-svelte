<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/p/pjhj7rb0v.css';
import '../../css/e/erb8o1b_l.css';
import '../../css/x/xh3omoblk.css';
import '../../css/n/ng24iabuf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="pjhj7rb0v"/><path class="erb8o1b_l"/><path class="xh3omoblk"/><path class="ng24iabuf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:chart-bar-horizontal" {...props}></Icon>
