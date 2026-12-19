<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yt38hzb3r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yt38hzb3r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flag-striped" {...props}></Icon>
