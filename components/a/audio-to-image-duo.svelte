<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jc5w4bbzj.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qo7oyccei.css';
import '../../css/n/ngdzi-z-s.css';
import '../../css/q/qp04yw7ln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jc5w4bbzj secondary"/><g class="dt0cm9dhy primary"><path class="qo7oyccei"/><path class="ngdzi-z-s"/><path class="qp04yw7ln"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:audio-to-image-duo" {...props}></Icon>
