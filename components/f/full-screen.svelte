<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tr0irgbmz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tr0irgbmz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:full-screen" {...props}></Icon>
