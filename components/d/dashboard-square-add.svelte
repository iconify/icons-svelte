<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gl8jhvbbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gl8jhvbbp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:dashboard-square-add" {...props}></Icon>
