<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d1s5fbjum.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d1s5fbjum"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-node-3" {...props}></Icon>
