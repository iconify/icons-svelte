<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z-p_9dmjv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z-p_9dmjv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:stroke-width" {...props}></Icon>
