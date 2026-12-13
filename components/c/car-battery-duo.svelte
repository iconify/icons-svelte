<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bzrobjcrv.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qp70dk9wy.css';
import '../../css/h/hrioxdb5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bzrobjcrv secondary"/><g class="dt0cm9dhy primary"><path class="qp70dk9wy"/><path class="hrioxdb5r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:car-battery-duo" {...props}></Icon>
