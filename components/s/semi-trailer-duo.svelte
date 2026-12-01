<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rc2o6w0vh.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uk0pygcnb.css';
import '../../css/y/ytcpg9bjq.css';
import '../../css/l/lqlgqksyh.css';
import '../../css/k/k6kg7ms6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rc2o6w0vh secondary"/><g class="dt0cm9dhy primary"><path class="uk0pygcnb"/><path class="ytcpg9bjq"/><path class="lqlgqksyh"/><path class="k6kg7ms6j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:semi-trailer-duo" {...props}></Icon>
