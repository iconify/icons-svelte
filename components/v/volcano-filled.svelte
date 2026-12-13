<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/om4lerbvv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="om4lerbvv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:volcano-filled" {...props}></Icon>
