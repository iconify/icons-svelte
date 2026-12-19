<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a8wlwmbwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a8wlwmbwy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sticker-circle" {...props}></Icon>
