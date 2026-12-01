<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mttgz0bfv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mttgz0bfv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:hospital-filled" {...props}></Icon>
