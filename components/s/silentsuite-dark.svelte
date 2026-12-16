<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ke_x7ubov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ke_x7ubov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:silentsuite-dark" {...props}></Icon>
