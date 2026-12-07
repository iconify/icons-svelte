<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m7jop9i9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m7jop9i9z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:arrows-from-axis-horizontal" {...props}></Icon>
