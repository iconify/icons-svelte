<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hro7f_bgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hro7f_bgc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="simple-icons:qwen" {...props}></Icon>
