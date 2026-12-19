<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xy8cwcm8v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xy8cwcm8v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-close" {...props}></Icon>
