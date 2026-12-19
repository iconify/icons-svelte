<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ki26v509w.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gt3qjab7j.css';
import '../../css/j/jilu9fbpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ki26v509w secondary"/><g class="dt0cm9dhy primary"><path class="gt3qjab7j"/><path class="jilu9fbpb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:circuit-fuse-duo" {...props}></Icon>
