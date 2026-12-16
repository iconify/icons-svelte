<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qzzf9xsie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qzzf9xsie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:remove-01" {...props}></Icon>
