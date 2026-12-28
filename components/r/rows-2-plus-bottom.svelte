<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z-p17h39e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z-p17h39e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:rows-2-plus-bottom" {...props}></Icon>
