<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ym1cxgbow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ym1cxgbow"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:playstation-x-filled" {...props}></Icon>
