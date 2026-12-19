<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/see4kf3pn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="see4kf3pn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-left-bar-4" {...props}></Icon>
