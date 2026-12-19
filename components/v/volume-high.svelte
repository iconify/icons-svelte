<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q0ep657bm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q0ep657bm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:volume-high" {...props}></Icon>
