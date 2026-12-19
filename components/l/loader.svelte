<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l_o5t1b4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l_o5t1b4q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:loader" {...props}></Icon>
