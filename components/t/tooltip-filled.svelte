<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vtb1_-bgt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vtb1_-bgt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tooltip-filled" {...props}></Icon>
