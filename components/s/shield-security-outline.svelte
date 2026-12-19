<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fzgz31bev.css';
import '../../css/q/q9ola53bp.css';
import '../../css/o/oma9a6bsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fzgz31bev"/><path class="q9ola53bp"/><path class="oma9a6bsc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-security-outline" {...props}></Icon>
