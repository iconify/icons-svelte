<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bglt3-brn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bglt3-brn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-horiz" {...props}></Icon>
