<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sr_7q-wzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sr_7q-wzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:devrant-logo-filled" {...props}></Icon>
