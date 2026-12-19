<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w5phewb9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w5phewb9u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:line-arrow-up-bold" {...props}></Icon>
