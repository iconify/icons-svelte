<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y240fbpmw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y240fbpmw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-right-down" {...props}></Icon>
