<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jaoahgb8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jaoahgb8i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:keyboard-bold" {...props}></Icon>
