<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lopyk6paw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lopyk6paw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:laptop-minimal-off" {...props}></Icon>
