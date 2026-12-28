<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ehou5-v9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ehou5-v9g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:webhook-off" {...props}></Icon>
