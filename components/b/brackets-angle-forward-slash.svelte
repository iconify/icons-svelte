<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ii95x537u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ii95x537u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-angle-forward-slash" {...props}></Icon>
