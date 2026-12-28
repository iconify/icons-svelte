<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c3x9prbtp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c3x9prbtp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-vertical-justify-start" {...props}></Icon>
