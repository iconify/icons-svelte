<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dp1_9qw9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dp1_9qw9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rosette-number-2-filled" {...props}></Icon>
