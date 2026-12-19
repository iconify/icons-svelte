<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j4rrlcb1y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j4rrlcb1y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:texture-2-effect" {...props}></Icon>
