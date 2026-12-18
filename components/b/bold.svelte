<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jusx4cpqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jusx4cpqf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bold" {...props}></Icon>
