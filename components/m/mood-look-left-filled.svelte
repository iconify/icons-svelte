<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y6puo_enz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y6puo_enz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-look-left-filled" {...props}></Icon>
