<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xvpvqs6ke.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xvpvqs6ke"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:line-height-2" {...props}></Icon>
