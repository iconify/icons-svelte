<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ctd-u7bjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ctd-u7bjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:color-contrast" {...props}></Icon>
