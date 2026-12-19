<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/snj1znk7w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="snj1znk7w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-pencil" {...props}></Icon>
