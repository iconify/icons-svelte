<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oouq292cu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oouq292cu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:clock-2-filled" {...props}></Icon>
