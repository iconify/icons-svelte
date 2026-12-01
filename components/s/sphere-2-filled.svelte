<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dm4r8rqet.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dm4r8rqet"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:sphere-2-filled" {...props}></Icon>
