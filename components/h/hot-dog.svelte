<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qp43g69gd.css';
import '../../css/w/wym2g7bgx.css';
import '../../css/l/lqiixburs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qp43g69gd"/><path class="wm-a wym2g7bgx"/><path class="lqiixburs wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hot-dog" {...props}></Icon>
