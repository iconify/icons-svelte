<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zm0rfhbrc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zm0rfhbrc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-video" {...props}></Icon>
