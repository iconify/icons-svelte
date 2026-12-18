<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xax4qjbkk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xax4qjbkk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-down-right" {...props}></Icon>
