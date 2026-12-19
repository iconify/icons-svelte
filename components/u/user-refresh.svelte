<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r42a8c_sb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r42a8c_sb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-refresh" {...props}></Icon>
