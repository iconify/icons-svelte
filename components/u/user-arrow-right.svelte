<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jaq9gxqwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jaq9gxqwn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-arrow-right" {...props}></Icon>
