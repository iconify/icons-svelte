<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g35-i3vnh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g35-i3vnh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round-x" {...props}></Icon>
