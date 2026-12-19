<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yohu6dbqz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yohu6dbqz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-notification" {...props}></Icon>
