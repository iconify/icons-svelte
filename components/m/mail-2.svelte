<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wnvww8bhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wnvww8bhn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-2" {...props}></Icon>
